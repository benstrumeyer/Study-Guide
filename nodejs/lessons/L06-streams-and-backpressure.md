# Streams and Backpressure
> **Move gigabytes through megabytes**: Streams let Node process arbitrarily large data in fixed memory by working one chunk at a time — and backpressure is the contract that keeps producers from outrunning consumers.

**Tier:** Advanced  ·  **Lesson handle:** Build a streaming pipeline that reads a large file, transforms it line-by-line, and writes the result using `pipeline()` with proper error handling — then prove, by measuring memory, why streaming beats buffering.

---

## Intuition

Imagine moving a warehouse's contents into a truck. Two strategies:

**Strategy A — Buffer everything:** Carry every box in your arms before walking to the truck. Fine for a small warehouse. For a million boxes, you collapse before taking a step.

**Strategy B — Stream:** Carry one box at a time. Your arms never hold more than one box, whether the warehouse has a thousand boxes or a billion — the memory footprint stays constant.

Node Streams are Strategy B applied to I/O. A `Readable` stream produces data in chunks. A `Writable` stream consumes chunks. The two sides talk so the producer slows down when the consumer's buffer fills up. That conversation is **backpressure**.

The other insight ties back to the event loop from Lesson 4. Reading a 4 GB file synchronously would block the loop for seconds. Streaming reads a chunk, yields control, reads another — the loop stays responsive the entire time.

You have already used streams without realizing it: `process.stdin`, `process.stdout`, `http.IncomingMessage`, `http.ServerResponse`, `fs.createReadStream`, `fs.createWriteStream`, `zlib.createGzip`. Understanding the abstraction reveals why the entire Node ecosystem is shaped the way it is.

---

## What's Actually Happening

### The Four Stream Types

Node exposes four abstract base classes in the `stream` module:

| Class | Direction | Example |
|---|---|---|
| `Readable` | Produces data | `fs.createReadStream`, `http.IncomingMessage` |
| `Writable` | Consumes data | `fs.createWriteStream`, `http.ServerResponse` |
| `Duplex` | Both, independently | `net.Socket` (TCP socket reads and writes independently) |
| `Transform` | Both, linked | `zlib.createGzip` (input in, compressed output out) |

A `Transform` is a special `Duplex` where the output is derived from the input. Every compression, encryption, or line-splitting operation you compose into a pipeline is a Transform.

### Internal Buffers and the High-Water Mark

Every Readable and Writable maintains an internal buffer. The **high-water mark** (`highWaterMark` option, defaulting to 16 KB for byte streams and 16 objects for object-mode streams) is the soft ceiling on that buffer. It is not a hard cap — data can exceed it — but crossing the mark triggers the backpressure signal.

> **Common misconception:** `highWaterMark` is NOT a memory limit. It is only the threshold at which the stream *signals* backpressure. If the producer ignores the signal, the buffer keeps growing without bound.

When a Readable's internal buffer exceeds its high-water mark, it stops calling `_read()` (the method that fetches data from the underlying source). When a Writable's buffer exceeds its high-water mark, `write()` returns `false`. When the buffer drains below the mark, it emits `'drain'`.

### Flowing vs. Paused Mode

A Readable starts in **paused mode**: it produces data only when you ask via `.read(n)`. It switches to **flowing mode** — emitting data as fast as the source provides it — when you attach a `'data'` listener, call `.resume()`, or pipe it somewhere.

```mermaid
stateDiagram-v2
    [*] --> Paused : stream created
    Paused --> Flowing : 'data' listener / .resume() / .pipe()
    Flowing --> Paused : .pause() / .unpipe() with no 'data' listeners
    Flowing --> [*] : source exhausted → 'end'
    Paused --> [*] : source exhausted → 'end'
```

**A Readable is born paused and only flows when something asks for data — pipe/pipeline manage these transitions for you.**

For most production code you will not manage this distinction yourself — `pipe` and `pipeline` handle it.

### `pipe` vs. `pipeline`

`readable.pipe(writable)` wires two streams together and handles the flowing/paused transitions. It also signals backpressure automatically: when the writable's `write()` returns `false`, pipe pauses the readable; when `'drain'` fires, pipe resumes it.

But `pipe` has a well-known flaw: **it does not propagate errors**. If the middle of a pipeline throws, the other streams are not automatically destroyed. You end up with open file handles and half-written output files sitting on disk forever.

> **Common misconception:** many developers assume `pipe` handles errors because it handles backpressure. It does not — an error in one stage leaves every other stage open. This is the single most common stream bug in production Node code.

`stream.pipeline(...streams, callback)` (available since Node 10, promise-based variant in Node 15 via `stream/promises`) fixes this. It:

1. Wires all the streams together.
2. Listens for errors on every stream.
3. Destroys all streams when any one errors.
4. Calls the callback (or rejects the promise) with the first error.
5. Calls the callback with no error when the pipeline finishes cleanly.

Always use `pipeline`, never bare `pipe`, for production pipelines.

### The Backpressure Contract in Detail

Here is the exact protocol between a producer and consumer:

```mermaid
sequenceDiagram
    participant P as Producer
    participant W as Writable (consumer)
    P->>W: write(chunk)
    W-->>P: returns true (buffer below highWaterMark)
    P->>W: write(chunk)
    W-->>P: returns false (buffer over highWaterMark)
    Note over P: MUST stop writing<br/>and wait
    W-->>P: emits 'drain' (buffer emptied below mark)
    P->>W: write(chunk) — resume
```

**`write()` returning `false` is an order to stop; `'drain'` is the permission to resume — ignore either and memory grows unbounded.**

When you ignore a `false` return value and keep writing anyway, Node does not crash immediately — it just keeps buffering your data in memory. For a fast producer (a CPU reading from an in-memory structure) and a slow consumer (a disk write or a network socket), this can fill your heap in seconds.

### Object Mode

By default, streams work in binary mode: chunks are `Buffer` or `string`. Setting `{ objectMode: true }` lets you push and read arbitrary JavaScript objects — common in ETL tools and database cursors. The high-water mark in object mode counts objects, not bytes.

### Async Iteration Over Streams

Since Node 12, every Readable is an async iterable. You can consume it with `for await...of`:

```js
const readable = fs.createReadStream('big.txt', { encoding: 'utf8' });
for await (const chunk of readable) {
  process(chunk);
}
```

This is backpressure-aware: the loop does not request the next chunk until it has finished processing the current one. It is also the cleanest way to consume a stream inside an `async` function — error handling is just a surrounding `try/catch`.

The catch: `for await` pauses between iterations, which can be slower than `pipeline` for pure throughput. For transformation pipelines, prefer `pipeline`. For reading and doing async work on each piece, `for await` is excellent.

### Implementing Custom Streams

You implement a custom Readable by extending the class and defining `_read(size)`:

```js
import { Readable } from 'stream';

class CounterReadable extends Readable {
  constructor(max) {
    super({ objectMode: true });
    this.current = 0;
    this.max = max;
  }

  _read() {
    if (this.current >= this.max) {
      this.push(null); // signals end-of-stream
      return;
    }
    this.push(this.current++);
  }
}
```

`push(null)` is the EOF signal. Never push after you have pushed `null`.

A custom Writable defines `_write(chunk, encoding, callback)`. You must call `callback()` when the chunk is consumed — this is what tells the stream machinery the consumer is ready for the next chunk.

A custom Transform defines `_transform(chunk, encoding, callback)` and optionally `_flush(callback)` for any trailing output after the input stream ends.

### Why Streams Belong in Your Mental Model

HTTP servers, database drivers, compression libraries, crypto libraries, test runners, and bundlers all use streams internally. When you see a method called `createXxxStream`, an option called `{ stream: true }`, or an event called `'data'`, you are looking at this same abstraction.

Streams are also where the EventEmitter pattern from Lesson 5 becomes load-bearing: every stream is an EventEmitter, and the `'error'`, `'end'`, `'finish'`, `'drain'`, and `'close'` events are the protocol.

---

## The Workflow (Copy This)

1. **Generate a large test file** so you have something real to measure against. A 500 MB file of synthetic text is enough to see memory difference clearly.
2. **Write the buffered version first** — load the whole file into memory, transform, write. Measure RSS before and after.
3. **Write the streaming version** using `fs.createReadStream`, a Transform that operates line-by-line, and `fs.createWriteStream` composed with `stream.pipeline`.
4. **Measure RSS** in the streaming version at the same points. Confirm it stays flat.
5. **Intentionally break backpressure** in a tiny demo to see the memory climb.
6. **Add error injection** to verify `pipeline` cleans up but bare `pipe` does not.

---

## Produce the Artifact

### Step 0 — Project Setup

```
mkdir streams-lesson && cd streams-lesson
npm init -y
```

No external dependencies needed — everything is in Node's standard library.

### Step 1 — Generate a Large Test File

```js
// generate.mjs
import { createWriteStream } from 'fs';

const out = createWriteStream('big.txt');
const LINE = 'The quick brown fox jumps over the lazy dog. '.repeat(20) + '\n';
const TARGET_BYTES = 500 * 1024 * 1024; // 500 MB
let written = 0;

function write() {
  let ok = true;
  while (written < TARGET_BYTES && ok) {
    written += LINE.length;
    ok = out.write(LINE);       // respects backpressure
  }
  if (written < TARGET_BYTES) {
    out.once('drain', write);   // wait for drain before continuing
  } else {
    out.end();
  }
}

write();
out.on('finish', () => console.log('Generated big.txt'));
```

Run: `node generate.mjs`

Notice how the generator itself uses the backpressure contract: it checks the return value of `write()` and waits for `'drain'` rather than stuffing unbounded data into the writable's buffer.

### Step 2 — The Buffered Version (Naive)

```js
// buffered.mjs
import { readFileSync, writeFileSync } from 'fs';

const startRSS = process.memoryUsage().rss;
console.log(`RSS before: ${(startRSS / 1024 / 1024).toFixed(1)} MB`);

// This loads the entire 500 MB into memory at once.
const content = readFileSync('big.txt', 'utf8');
const transformed = content
  .split('\n')
  .map(line => line.toUpperCase())
  .join('\n');

writeFileSync('out-buffered.txt', transformed);

const endRSS = process.memoryUsage().rss;
console.log(`RSS after:  ${(endRSS / 1024 / 1024).toFixed(1)} MB`);
console.log(`Delta:      ${((endRSS - startRSS) / 1024 / 1024).toFixed(1)} MB`);
```

Run: `node --max-old-space-size=512 buffered.mjs`

On a 500 MB file you will likely see a heap OOM kill, or RSS ballooning to several hundred MB — once for the raw string, once for the split array, once for the transformed array, once for the joined string, and once for the write buffer. JavaScript strings are UTF-16, so the memory cost is higher than the raw file size.

### Step 3 — The Streaming Version

```js
// streaming.mjs
import { createReadStream, createWriteStream } from 'fs';
import { Transform } from 'stream';
import { pipeline } from 'stream/promises';

// A Transform that buffers input until it sees newlines,
// then emits complete uppercase lines.
class UppercaseLines extends Transform {
  constructor() {
    super({ decodeStrings: false }); // work in string mode
    this._buffer = '';
  }

  _transform(chunk, _encoding, callback) {
    this._buffer += chunk;
    const lines = this._buffer.split('\n');
    // Keep the last (potentially incomplete) line in the buffer.
    this._buffer = lines.pop();
    for (const line of lines) {
      this.push(line.toUpperCase() + '\n');
    }
    callback(); // signal: ready for the next chunk
  }

  _flush(callback) {
    // Emit any remaining partial line at end-of-stream.
    if (this._buffer) {
      this.push(this._buffer.toUpperCase());
    }
    callback();
  }
}

async function run() {
  const startRSS = process.memoryUsage().rss;
  console.log(`RSS before: ${(startRSS / 1024 / 1024).toFixed(1)} MB`);

  await pipeline(
    createReadStream('big.txt', { encoding: 'utf8', highWaterMark: 64 * 1024 }),
    new UppercaseLines(),
    createWriteStream('out-streaming.txt')
  );

  const endRSS = process.memoryUsage().rss;
  console.log(`RSS after:  ${(endRSS / 1024 / 1024).toFixed(1)} MB`);
  console.log(`Delta:      ${((endRSS - startRSS) / 1024 / 1024).toFixed(1)} MB`);
  console.log('Done.');
}

run().catch(err => {
  console.error('Pipeline failed:', err);
  process.exitCode = 1;
});
```

Run: `node streaming.mjs`

You will see the RSS delta stay in the low tens of megabytes regardless of file size. That is backpressure working correctly: the readable pauses whenever the writable's buffer is full, so no more than a few highWaterMark-sized chunks live in memory at any moment.

### Step 4 — Monitor RSS Continuously

```js
// streaming-monitored.mjs
import { createReadStream, createWriteStream } from 'fs';
import { Transform } from 'stream';
import { pipeline } from 'stream/promises';

class UppercaseLines extends Transform {
  constructor() {
    super({ decodeStrings: false });
    this._buffer = '';
  }
  _transform(chunk, _enc, cb) {
    this._buffer += chunk;
    const lines = this._buffer.split('\n');
    this._buffer = lines.pop();
    for (const line of lines) this.push(line.toUpperCase() + '\n');
    cb();
  }
  _flush(cb) {
    if (this._buffer) this.push(this._buffer.toUpperCase());
    cb();
  }
}

// Log RSS every 500ms while the pipeline runs.
const monitor = setInterval(() => {
  const rss = (process.memoryUsage().rss / 1024 / 1024).toFixed(1);
  process.stdout.write(`\rRSS: ${rss} MB   `);
}, 500);

await pipeline(
  createReadStream('big.txt', { encoding: 'utf8', highWaterMark: 64 * 1024 }),
  new UppercaseLines(),
  createWriteStream('out-streaming.txt')
);

clearInterval(monitor);
console.log('\nDone.');
```

Watch the RSS number as the pipeline runs. On a healthy pipeline it oscillates in a small band, never climbing monotonically.

### Step 5 — Intentionally Break Backpressure

```js
// broken-backpressure.mjs
// DO NOT use this pattern in production. This is a demonstration only.
import { createReadStream, createWriteStream } from 'fs';

const reader = createReadStream('big.txt', { encoding: 'utf8' });
const writer = createWriteStream('out-broken.txt');

const monitor = setInterval(() => {
  const rss = (process.memoryUsage().rss / 1024 / 1024).toFixed(1);
  process.stdout.write(`\rRSS: ${rss} MB   `);
}, 200);

reader.on('data', chunk => {
  // We are ignoring the return value of write().
  // If writer is slow (e.g., writing to a network filesystem),
  // this stuffs data into writer's internal buffer without limit.
  writer.write(chunk.toUpperCase());
});

reader.on('end', () => {
  writer.end();
  clearInterval(monitor);
  console.log('\nDone.');
});

writer.on('error', err => {
  clearInterval(monitor);
  console.error(err);
});
```

On a fast local disk you may not see a dramatic difference because both read and write are similarly fast. To exaggerate the effect, replace `createWriteStream` with a custom SlowWritable that always returns `false` from `write()` and only drains after a timeout — you will see RSS climb linearly.

### Step 6 — Verify `pipeline` Cleans Up but `pipe` Does Not

```js
// error-handling.mjs
import { createReadStream, createWriteStream } from 'fs';
import { Transform } from 'stream';
import { pipeline } from 'stream/promises';

class BombTransform extends Transform {
  constructor() {
    super();
    this._chunks = 0;
  }
  _transform(chunk, _enc, cb) {
    this._chunks++;
    if (this._chunks > 5) {
      cb(new Error('BombTransform: simulated failure after 5 chunks'));
    } else {
      this.push(chunk);
      cb();
    }
  }
}

// --- pipeline version (correct) ---
try {
  await pipeline(
    createReadStream('big.txt'),
    new BombTransform(),
    createWriteStream('out-pipeline-error.txt')
  );
} catch (err) {
  console.log('pipeline caught:', err.message);
  // All three streams are already destroyed. No leaked handles.
}

// --- pipe version (broken) ---
const reader = createReadStream('big.txt');
const bomb = new BombTransform();
const writer = createWriteStream('out-pipe-error.txt');

reader.pipe(bomb).pipe(writer);

bomb.on('error', err => {
  console.log('bomb errored:', err.message);
  // reader and writer are NOT automatically destroyed.
  // reader is still open and emitting data into... nowhere.
  // writer is still open with a dangling file handle.
  // You must manually destroy them:
  reader.destroy();
  writer.destroy();
});
```

Inspecting open handles with a debugger after the pipe version will show the unclosed streams. With `pipeline`, they are gone.

### Step 7 — Composing Multiple Transforms

```js
// multi-transform.mjs
import { createReadStream, createWriteStream } from 'fs';
import { Transform } from 'stream';
import { pipeline } from 'stream/promises';
import { createGzip } from 'zlib';

class UppercaseLines extends Transform {
  constructor() {
    super({ decodeStrings: false });
    this._buffer = '';
  }
  _transform(chunk, _enc, cb) {
    this._buffer += chunk;
    const lines = this._buffer.split('\n');
    this._buffer = lines.pop();
    for (const line of lines) this.push(line.toUpperCase() + '\n');
    cb();
  }
  _flush(cb) {
    if (this._buffer) this.push(this._buffer.toUpperCase());
    cb();
  }
}

class LineCounter extends Transform {
  constructor() {
    super({ decodeStrings: false });
    this.count = 0;
  }
  _transform(chunk, _enc, cb) {
    const newlines = (chunk.match(/\n/g) || []).length;
    this.count += newlines;
    this.push(chunk); // pass through unchanged
    cb();
  }
  _flush(cb) {
    console.log(`Lines processed: ${this.count}`);
    cb();
  }
}

const counter = new LineCounter();

await pipeline(
  createReadStream('big.txt', { encoding: 'utf8' }),
  new UppercaseLines(),
  counter,
  createGzip(),                          // built-in zlib Transform
  createWriteStream('out-final.txt.gz')
);

console.log('Written and compressed.');
```

Each Transform in the pipeline is a composable unit. Adding gzip compression requires one line — `createGzip()` — inserted at the right position. The backpressure contract flows through every stage automatically.

### Step 8 — Async Iterator Pattern

```js
// async-iterator.mjs
import { createReadStream } from 'fs';
import { createInterface } from 'readline';

// readline.createInterface wraps a Readable as a line-by-line async iterator.
// This is the idiomatic way to read a file line by line in modern Node.
async function countLongLines(path, minLength) {
  const rl = createInterface({
    input: createReadStream(path, { encoding: 'utf8' }),
    crlfDelay: Infinity,
  });

  let count = 0;
  for await (const line of rl) {
    if (line.length >= minLength) count++;
  }
  return count;
}

const result = await countLongLines('big.txt', 100);
console.log(`Lines >= 100 chars: ${result}`);
```

`readline.createInterface` is itself built on streams. The `for await` loop pulls one line at a time, and backpressure is implicit: the event loop idles between iterations, preventing the file read from racing ahead.

---

## Pitfalls

### 1. Using `pipe` Instead of `pipeline`

**Symptom:** An error in one stream silently hangs the process, or you find open file handles accumulating over time.

**Fix:** Always import `pipeline` from `'stream/promises'` and `await` it. Treat bare `pipe` as a code smell in production code.

```js
// Wrong
readable.pipe(transform).pipe(writable);

// Right
import { pipeline } from 'stream/promises';
await pipeline(readable, transform, writable);
```

### 2. Forgetting to Call `callback()` in `_transform`

**Symptom:** The pipeline silently stalls after the first chunk. No error, no output, no completion.

**Fix:** Every code path through `_transform` must call `callback()` exactly once — including error paths.

```js
// Wrong — callback never called on error
_transform(chunk, _enc, callback) {
  try {
    this.push(process(chunk));
    callback();
  } catch (err) {
    // forgot to call callback(err) — pipeline freezes
  }
}

// Right
_transform(chunk, _enc, callback) {
  try {
    this.push(process(chunk));
    callback();
  } catch (err) {
    callback(err); // propagates to pipeline's error handler
  }
}
```

### 3. Pushing After `null` (End of Stream)

**Symptom:** `ERR_STREAM_PUSH_AFTER_EOF` error.

**Fix:** Once you push `null`, the stream is closed. Do not call `push()` again. Move any final data into `_flush`.

```js
// Wrong
_transform(chunk, _enc, cb) {
  this.push(null);         // premature EOF
  this.push(chunk);        // error: push after EOF
  cb();
}

// Right: push null only from _flush or at the true end
_flush(cb) {
  if (this._remainder) this.push(this._remainder);
  cb(); // pipeline calls push(null) implicitly after _flush's cb
}
```

### 4. Ignoring `write()` Return Value and Missing `'drain'`

**Symptom:** Memory climbs linearly when streaming fast data to a slow consumer. Process eventually OOM-kills.

**Fix:** If you are writing to a stream directly (not through `pipeline`), respect the return value of `write()` and pause production on `false`:

```js
function writeChunk(writable, chunk) {
  const ok = writable.write(chunk);
  if (!ok) {
    return new Promise(resolve => writable.once('drain', resolve));
  }
}
```

Or just use `pipeline`, which handles this for you.

### 5. Not Setting `encoding` on `createReadStream` When You Need Strings

**Symptom:** Your transform receives `Buffer` objects instead of strings; string methods like `.split('\n')` convert the buffer to its default string representation before splitting, producing garbage.

**Fix:** Either pass `{ encoding: 'utf8' }` to `createReadStream`, or handle `Buffer` input in your transform explicitly, or set `decodeStrings: false` on a Transform that was already given strings upstream.

### 6. Forgetting `_flush` for Stateful Transforms

**Symptom:** The last line or last record is silently dropped. You process 999,999 lines out of a million.

**Fix:** Any Transform that buffers partial state — a line assembler, a JSON record accumulator, a CSV parser — must implement `_flush` to emit whatever remains when the input stream ends.

### 7. Leaking Streams Because They Were Never Destroyed

**Symptom:** After an early exit or timeout, file handles accumulate. The process does not exit cleanly. `lsof` shows open handles growing.

**Fix:** If you hold a reference to a stream outside of `pipeline`, call `.destroy(optionalError)` when you are done with it (or when an error occurs). `pipeline` does this for you, which is another reason to prefer it.

### 8. Confusing `'end'` and `'finish'`

- `'end'` — emitted by a **Readable** when there is no more data to consume.
- `'finish'` — emitted by a **Writable** when all data has been flushed to the underlying resource.

Listening for `'end'` on a Writable or `'finish'` on a Readable will silently never fire. With `pipeline`, you rarely need to listen for either — the promise resolves when the pipeline finishes cleanly.

### 9. Object Mode Mixing

**Symptom:** `ERR_INVALID_ARG_TYPE` when connecting an object-mode stream to a byte-mode stream.

**Fix:** Object-mode streams cannot be piped directly to byte-mode streams (like `fs.createWriteStream`). You need a Transform in between that serializes objects to strings or Buffers (e.g., `JSON.stringify(obj) + '\n'`).

### 10. Using `highWaterMark` Wrong

The `highWaterMark` is not a hard memory limit. It is the threshold at which the stream signals backpressure. If your producer ignores that signal, memory still grows. The high-water mark only works correctly when paired with the full backpressure contract.

---

## Terms Used

**Readable** — A stream that produces data. Consumers pull from it or attach a `'data'` listener.

**Writable** — A stream that consumes data. Producers push into it via `.write(chunk)`.

**Duplex** — A stream that is both Readable and Writable simultaneously, with independent read and write sides (e.g., a TCP socket).

**Transform** — A Duplex where the output is derived from the input. Implements `_transform(chunk, encoding, callback)` and optionally `_flush(callback)`.

**Flowing mode** — A Readable is in flowing mode when it emits `'data'` events as fast as the underlying source provides data. Triggered by attaching a `'data'` listener, calling `.resume()`, or piping.

**Paused mode** — A Readable does not emit data until `.read()` is called. The default initial state.

**Backpressure** — The signal from a Writable to a Readable that the consumer's buffer is full and the producer should pause. Communicated via `write()` returning `false` and the `'drain'` event.

**High-water mark** — The soft buffer-size threshold that triggers backpressure signals. Defaults to 16 KB for byte streams, 16 objects for object-mode streams.

**`pipe()`** — Instance method on Readable that wires it to a Writable, handling flowing/paused transitions and backpressure. Does not propagate errors.

**`pipeline()`** — Static function from `'stream'` or `'stream/promises'` that wires multiple streams together with automatic error propagation and stream cleanup on failure.

**Object mode** — A stream configuration (`{ objectMode: true }`) that allows pushing arbitrary JavaScript values instead of Buffers or strings.

**`'drain'` event** — Emitted by a Writable when its internal buffer has drained below the high-water mark and it is safe for the producer to resume writing.

**`'end'` event** — Emitted by a Readable when there is no more data to consume.

**`'finish'` event** — Emitted by a Writable when `.end()` has been called and all buffered data has been flushed to the underlying resource.

**`push(null)`** — The EOF signal for a Readable. Tells consumers that the stream has ended. Must be called exactly once, and no further `push()` calls may follow.

**`_flush(callback)`** — Hook called on a Transform after the input stream ends but before the output stream ends. Use it to emit any buffered remainder.

**Async iterable** — An object implementing `Symbol.asyncIterator`. All Readables implement this interface in modern Node, enabling `for await...of` consumption.

---

## Going Deeper

### Things to Explore Next

**`stream.compose()`** — Introduced in Node 16, this creates a single Transform from an array of streams, so you can export a composed pipeline as a reusable unit without exposing the internal stages.

**`ReadableStream` / `WritableStream` (Web Streams API)** — Node 18+ ships the WHATWG Web Streams API alongside Node's native streams. They share the same backpressure philosophy but different APIs. Important when writing code that runs in both Node and the browser (e.g., Cloudflare Workers, Deno).

**`stream.Readable.from(iterable)`** — Converts any sync or async iterable (arrays, generators, async generators) into a Node Readable. This is the cleanest way to create a Readable from in-memory data without subclassing.

**`AbortSignal` integration** — `pipeline(a, b, c, { signal: abortController.signal })` allows you to cancel a running pipeline. Critically important for request-scoped pipelines in HTTP servers.

**`zlib`, `crypto`, and `fs`** — Now that you understand Transform streams, reading the zlib source (it is a Transform) and the crypto stream interfaces (also Transforms) will look obvious rather than magical.

**Measuring with `--inspect`** — Start your stream-heavy process with `node --inspect streaming.mjs` and attach Chrome DevTools to watch the heap in real time while the pipeline runs. You can trigger a heap snapshot at different points and compare retained sizes.

### Bridge to Lesson 7

Streams taught you that Node moves data without blowing up memory — but what happens when something goes wrong in the middle of a long-running pipeline? The next lesson, **Error Handling and Resource Lifecycle**, builds a disciplined model for how errors propagate through async call stacks, how you classify and wrap errors with custom classes, and how you guarantee cleanup of resources — file handles, database connections, streams — even when the path through your code ends unexpectedly. The `'error'` event and `destroy()` patterns you saw here are the foundation that lesson systematizes.

---

## Check yourself

1. What exactly does a Writable's `write()` returning `false` mean, and what must the producer do next?
2. Why should production code use `pipeline` instead of `pipe`? Name the specific failure mode of `pipe`.
3. What is the difference between the `'end'` and `'finish'` events, and which stream type emits each?
4. A stateful line-splitting Transform processes 999,999 of 1,000,000 lines. Which method was forgotten, and what does it do?
5. Is `highWaterMark` a memory limit? What actually bounds memory in a healthy pipeline?

<details><summary>Answers</summary>

1. The writable's internal buffer has exceeded its high-water mark. The producer must stop writing and wait for the `'drain'` event before resuming; ignoring it causes unbounded buffering in memory.
2. `pipe` does not propagate errors: if one stage errors, the other streams are not destroyed, leaking file handles and leaving half-written output. `pipeline` listens for errors on every stream, destroys all of them on failure, and surfaces the first error via callback or rejected promise.
3. `'end'` is emitted by a Readable when there is no more data to consume; `'finish'` is emitted by a Writable when all data has been flushed to the underlying resource. Listening for the wrong one on the wrong type never fires.
4. `_flush(callback)`. It runs after the input ends but before the output ends, giving the Transform a chance to emit any buffered remainder — here, the final line with no trailing newline.
5. No — it is a soft threshold that triggers the backpressure signal (`_read()` stops being called; `write()` returns `false`). Memory stays bounded only when the producer honors the contract, which `pipeline` and `pipe` do automatically.

</details>

---

## TL;DR

- Streams process data chunk-by-chunk in constant memory; buffering loads everything and OOMs on large inputs.
- Four types: `Readable` (produces), `Writable` (consumes), `Duplex` (both, independent), `Transform` (both, output derived from input).
- Backpressure contract: `write()` returns `false` → stop; `'drain'` → resume. Ignore it and memory grows without bound.
- `highWaterMark` (default 16 KB bytes / 16 objects) is a soft signal threshold, not a memory cap.
- Always use `stream.pipeline` (promise form in `stream/promises`), never bare `pipe` — `pipe` does not propagate errors or destroy streams on failure.
- Custom streams: Readable implements `_read` and ends with `push(null)`; Writable implements `_write` and must call `callback()`; Transform implements `_transform` + `_flush` for buffered remainders.
- Every code path in `_transform` must call `callback()` exactly once, or the pipeline silently stalls.
- Stateful Transforms need `_flush` or the last partial record is silently dropped.
- Every Readable is an async iterable (`for await...of`) — backpressure-aware and ideal for per-item async work; `pipeline` is faster for pure transformation throughput.
- `'end'` = Readable done producing; `'finish'` = Writable done flushing.
