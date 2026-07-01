# Web Workers + IndexedDB

> The browser gives you a second (and third, and fourth…) thread via Web Workers, and a real async database via IndexedDB — both APIs are already there, no install required, and together they let you build apps that stay responsive and work offline.

## Intuition

**Web Worker** — imagine your main chef (the UI thread) is taking an order and plating food at the same time. One complicated dish blocks everything else. A Web Worker is a **second chef in a back kitchen**: you shout the task through a window (`postMessage`), they work independently, and shout the result back when done. The dining room (your UI) keeps running the whole time.

**IndexedDB vs localStorage** — `localStorage` is a sticky note on your monitor: fast to grab, but tiny, string-only, and it blocks the whole browser to read/write. IndexedDB is a **filing cabinet with labeled drawers and locks** (transactions): it holds megabytes of structured data, reads/writes happen asynchronously (so the UI thread never stalls), and a transaction either fully commits or fully rolls back — no half-written state.

## What's actually happening

**Web Workers** run in a separate OS thread. The main thread and the worker share no memory by default — data crosses the boundary via **structured clone**, which deep-copies anything JSON-serializable (plus typed arrays, Blobs, etc.). Because there's no shared memory, there are no race conditions, but there's also no DOM access from inside a worker — it can only compute and message back.

`new Worker(url)` boots the worker. `worker.postMessage(data)` sends a clone of `data` to the worker's `self.onmessage`. The worker calls `self.postMessage(result)` to reply, and the main thread receives it via `worker.onmessage`. You can transfer ownership of typed arrays (zero-copy) with the `transfer` argument if you need raw speed.

**IndexedDB** is an in-browser object store. The full flow:
1. `indexedDB.open(name, version)` — opens (or creates) the database; the `onupgradeneeded` callback runs if the schema needs changing.
2. Every read/write happens inside a **transaction** (`db.transaction(store, mode)`). Mode is `'readonly'` or `'readwrite'`.
3. The object store (`tx.objectStore(name)`) exposes request-based methods: `.add()`, `.put()`, `.delete()`, `.getAll()`, etc. Each returns an `IDBRequest` — you listen for `.onsuccess` / `.onerror`.
4. The transaction commits automatically when all its requests have settled and no new ones are opened.

The API is intentionally low-level (and notoriously verbose — libraries like Dexie.js wrap it). The PoC uses raw `IDBDatabase` so you can see every layer.

## Walkthrough

The demo has two panels that teach independently.

**Left — Worker vs main thread.** A spinner animation runs continuously to prove the UI thread is alive. Clicking "Run on main thread" executes a trial-division prime sieve for 500,000 numbers synchronously — the spinner freezes because JavaScript is single-threaded and nothing else can run while that loop occupies the call stack. Clicking "Run in Worker" does the identical computation but inside a Blob-URL Worker: `postMessage(limit)` fires the work, the main thread returns to event-loop duty (spinner keeps spinning), and `worker.onmessage` delivers the result seconds later with no freeze. The spinner is your visual proof — frozen means blocked, spinning means alive.

The worker source is inlined as a `Blob` URL (`URL.createObjectURL`) so no separate file is needed. This is a common pattern for self-contained workers in a bundled app.

**Right — IndexedDB notes.** Notes are stored in an IndexedDB object store with `autoIncrement` keys. On mount, `openDb()` fires `indexedDB.open()` asynchronously — the UI renders immediately and the status line updates when the DB is ready. Adding a note opens a `'readwrite'` transaction, calls `.add()`, waits for `oncomplete`, then re-reads all notes with a `'readonly'` transaction and rebuilds the list. Deleting a note does the same pattern. Reload the page — notes survive because IndexedDB persists to disk, not just memory. The DevTools → Application → IndexedDB panel lets you inspect the object store directly.

**Teardown.** The cleanup function terminates any live worker, revokes the Blob URL (freeing memory), closes the DB connection, and clears the DOM — matching the same discipline shown in L01.

## Tools

- **`new Worker(url)`** — spawns an isolated thread; pass a script URL or a `blob:` URL for inlined workers.
- **`postMessage(data)` / `onmessage`** — the only channel between threads; data is deep-cloned via structured clone (no shared references).
- **`URL.createObjectURL(blob)` / `URL.revokeObjectURL(url)`** — inline a worker script without a separate file; always revoke on teardown to free memory.
- **`worker.terminate()`** — forcibly stops the worker; call this in cleanup to prevent orphaned threads.
- **`indexedDB.open(name, version)`** — opens or creates a database; `onupgradeneeded` is where you create/alter object stores.
- **`IDBTransaction`** — wraps a set of reads/writes; either fully commits or fully aborts; always use `'readwrite'` mode for writes, `'readonly'` for reads (allows parallelism).
- **`IDBObjectStore.add()` / `.getAll()` / `.delete()`** — the core CRUD surface; each is request-based and non-blocking.
- **DevTools → Performance tab** — record a trace; the main-thread flame chart will show the blocking prime sieve as a single red long task vs the worker version that barely touches the main thread.
- **DevTools → Application → Web Workers** — lists running workers; inspect their scope and send test messages.
- **DevTools → Application → IndexedDB** — browse object stores, inspect records, manually delete entries; essential for debugging persistence issues.
- **DevTools → Application → Storage → Quota** — see how much origin storage is used; IndexedDB shares the quota with Cache Storage and OPFS.
- **Dexie.js** — a promise-based wrapper over IndexedDB that eliminates the request-callback boilerplate; use it in production unless you need the lowest-level control.
