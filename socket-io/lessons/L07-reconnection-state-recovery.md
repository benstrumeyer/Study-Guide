# Reconnection, Backoff, and State Recovery

> **Connections drop constantly — build for it**: tune reconnection and backoff to survive server bounces without stampeding, and use Connection State Recovery to replay what clients missed.

**Tier:** Advanced  ·  **Lesson handle:** An app that survives a forced server bounce — backs off with jitter, reconnects, and either recovers buffered state or falls back to a clean re-sync — without reconnect storms or duplicate side effects.

---

## Intuition

Imagine a massive concert venue where the PA system cuts out for thirty seconds. When it comes back, ten thousand people don't all shout "can you hear me now?" at exactly the same millisecond. If they did, the resulting noise would drown the answer. Instead, people wait a moment, look around, then try again at staggered, unpredictable times. The room recovers gracefully.

That is the whole story of reconnection backoff and jitter. A Socket.IO client is one person in that crowd. Your server is the PA system. When the connection drops — whether from a mobile handoff, a flaky WiFi router, a pod restart, or a rolling deploy — every connected client wakes up at roughly the same moment and wants back in. Without careful delay and randomization, they all hammer the server simultaneously at identical intervals: 1 s, 2 s, 4 s, 8 s. The recovering server sees wave after wave of thundering load, exactly when it is most vulnerable.

The second half of the story is what happens after the client gets back in. The server was pushing events while the client was gone. Did it buffer them? For how long? Can the client prove it is the same session? If yes, state recovery replays the missed events as if the client never left. If no — the session expired, the buffer was too small, or the feature is not enabled — the client has to re-sync from scratch. Both outcomes need explicit handling or you get silent data loss, duplicate events, or phantom state.

---

## What's actually happening

### The reconnection loop and Manager

Socket.IO separates concerns between the `Manager` and the `Socket`. The `Manager` owns the underlying Engine.IO connection and drives the reconnect loop. The `Socket` is the logical channel layered on top. When a transport drops, the Manager fires the reconnect machinery; the Socket's `disconnect` event fires on the logical layer.

The Manager implements **exponential backoff with randomization**. The delay before attempt _n_ is roughly:

```
delay(n) = min(initialDelay * 2^n, maxDelay) * (1 ± randomizationFactor)
```

The relevant client-side options (all set on the Manager, i.e. the `io(...)` call, not the individual socket):

| Option | Default | What it controls |
|---|---|---|
| `reconnection` | `true` | Toggle the entire reconnect loop on/off |
| `reconnectionAttempts` | `Infinity` | Give up after this many failures |
| `reconnectionDelay` | `1000` ms | Initial delay before first retry |
| `reconnectionDelayMax` | `5000` ms | Upper cap on computed delay |
| `randomizationFactor` | `0.5` | Multiplied by the computed delay to produce a random spread; default spreads ±50% around the base delay |
| `timeout` | `20000` ms | How long the manager waits for a `connect` response before declaring a failed attempt |

With the defaults, attempt 1 waits somewhere between 500 ms and 1500 ms, attempt 2 between 1000 ms and 3000 ms, and so on up to a ceiling near 2500–7500 ms. The randomization is what converts "all clients fire at 1000 ms" into "clients fire scattered across a 1-second window" — critically important when hundreds or thousands of clients reconnect after a server restart.

### Fatal vs. non-fatal disconnections

Not every disconnect triggers the automatic reconnect loop. The `disconnect` event payload tells you why:

| Reason | `socket.active` | Auto-reconnect? |
|---|---|---|
| `transport close` | `true` | Yes — network drop, mobile handoff, idle timeout |
| `transport error` | `true` | Yes — server killed mid-poll, TLS error |
| `ping timeout` | `true` | Yes — server went dark without clean close |
| `io server disconnect` | `false` | No — server called `socket.disconnect()` deliberately |
| `io client disconnect` | `false` | No — client called `socket.disconnect()` deliberately |

`socket.active` is the single boolean you check in the `disconnect` handler: `true` means "the Manager will handle this, sit tight"; `false` means "something deliberate happened, reconnect manually if appropriate."

This matters enormously for auth. If the server disconnects a client because its JWT expired (Rung 6's pattern), the reason is `io server disconnect`, `socket.active` is `false`, and the client must refresh the token and call `socket.connect()` explicitly — not blindly retry with the old credential.

```mermaid
stateDiagram-v2
    [*] --> Connected
    Connected --> NonFatalDisconnect: transport close, transport error, or ping timeout
    Connected --> FatalDisconnect: io server disconnect or io client disconnect
    NonFatalDisconnect --> Reconnecting: socket.active true, Manager backs off with jitter
    Reconnecting --> Connected: attempt succeeds
    Reconnecting --> Reconnecting: attempt fails, delay grows
    Connected --> Recovered: socket.recovered true, buffered events replayed
    FatalDisconnect --> [*]: socket.active false, no auto-retry
```
*`socket.active` is the fork: `true` means sit tight and let the Manager retry, `false` means the disconnect was deliberate and only a manual `socket.connect()` restarts the cycle.*

### The thundering herd in detail

A server restart is the worst case. In production you might have 50,000 connected clients. The server goes down at T=0. All 50,000 clients enter the reconnect loop simultaneously. Without jitter, the first wave hits at T=1000 ms: 50,000 TCP SYN packets, 50,000 Engine.IO handshakes, 50,000 Socket.IO upgrade sequences — all at once. The server, which just started up and is still warming caches, gets slammed. It may drop some connections. Those clients retry at T=2000 ms. The server gets slammed again. This continues for minutes, keeping the server perpetually overloaded.

Jitter breaks the wave into a continuous drizzle. With `randomizationFactor: 0.5` and a 1 s initial delay, attempts scatter across a 500–1500 ms window. A server handling 100 connections/second can absorb 50,000 reconnects in about 10 minutes of drizzle rather than dying under 50,000 simultaneous attempts.

**Practical implication**: do not set `randomizationFactor: 0`. Do not set `reconnectionDelay` to an absurdly small value like 100 ms for "snappier UX". The defaults are calibrated for production. If you change them, reason about what happens at your fleet's peak connection count.

### Connection State Recovery (CSR)

Introduced in Socket.IO v4.6.0, Connection State Recovery is an opt-in server feature that buffers events during a client's absence and replays them when the client reconnects within the configured window.

**How the handshake works:**

1. On initial connection, the server issues a private session ID alongside the public socket ID.
2. The server starts tracking which events it has sent to this client, assigning each a monotonically increasing offset.
3. On reconnect, the client sends its session ID and its last-seen offset in the handshake.
4. The server looks up the session. If it is still alive (within `maxDisconnectionDuration`) and the adapter has the buffered packets, it replays everything after the client's offset.
5. The client receives `socket.recovered === true` on the `connect` event. The rooms are restored; missed events arrive immediately after reconnect.

**What gets restored:**

- Socket ID (the client gets the same logical identity)
- Room memberships
- `socket.data` (arbitrary server-side per-socket state)
- All events emitted to this socket that the client missed

**What does NOT get restored:**

- Events emitted before the feature was enabled
- Events that exceeded the `maxDisconnectionDuration` window
- Events that were sent to a room the socket was in — those are emitted to the room, not directly to the socket, so they are only buffered if the server explicitly emitted to the socket itself
- Sessions after a deliberate `socket.disconnect()` call — CSR is for *unexpected* disconnections only

**Server configuration:**

```javascript
const io = new Server(httpServer, {
  connectionStateRecovery: {
    maxDisconnectionDuration: 2 * 60 * 1000, // 2 minutes — tune to your use case
    skipMiddlewares: true, // skip auth middleware on successful recovery
  }
});
```

`skipMiddlewares: true` is the common setting: if the session was already authenticated and you trust the session ID, there is no need to re-run the full auth middleware chain. Set it to `false` if your middleware does more than just authentication (e.g., rate limiting, feature flags) and you want those checks on every reconnect regardless.

**Adapter compatibility caveat**: CSR buffers sessions in memory on the server node that handled the original connection. The built-in in-memory adapter works fine for a single server. For multi-node deployments (Rung 8), the Redis adapter also supports CSR — session state is stored in Redis so any node in the cluster can recover the session. The MongoDB adapter supports it as well. However, **not all third-party adapters support CSR** — check the adapter's documentation before enabling this feature at scale. If you are running the cluster adapter or a custom adapter, verify support explicitly.

### The fallback: manual re-sync

When `socket.recovered` is `false` — either CSR is disabled, the session expired, or the adapter does not support it — the client has no missed events delivered automatically. The server's `connection` handler runs as if the client is brand new.

The canonical fallback pattern uses a **client-side offset** the application tracks itself:

```javascript
// Client: track the last event ID the client successfully processed
let serverOffset = localStorage.getItem('serverOffset') ?? 0;

socket.on('connect', () => {
  if (!socket.recovered) {
    socket.emit('catch-up', { since: serverOffset });
  }
});

socket.on('chat message', (msg, id) => {
  serverOffset = id;
  localStorage.setItem('serverOffset', id);
  // render msg
});
```

```javascript
// Server: handle catch-up
socket.on('catch-up', async ({ since }) => {
  const missed = await db.query('SELECT * FROM messages WHERE id > ? ORDER BY id', [since]);
  for (const row of missed) {
    socket.emit('chat message', row.content, row.id);
  }
});
```

This is the pattern Socket.IO's own tutorial uses in Step 7. It is explicit, portable, and works whether or not CSR is enabled — making it a good safety net even when CSR is on.

### Idempotency and duplicate events

Here is the subtle trap: a client reconnects and receives catch-up events. If the client crashed mid-processing and did not persist its offset, it may receive the same events twice. Or CSR replays events but the client also fetches catch-up because of a race. Either way, your event handlers must be **idempotent** — applying the same event twice produces the same result as applying it once.

For UI state, idempotency usually falls out naturally (rendering the same message twice just overwrites). For side effects — incrementing a counter, charging a card, sending an email — idempotency is non-trivial and requires deduplication by event ID at the application layer. The offset/ID field on each event is the key: persist it, check before applying, discard if already seen.

---

## The workflow (copy this)

This is a complete walkthrough. Run it in a fresh directory.

### 1. Set up the project

```bash
mkdir socket-reconnect-demo && cd socket-reconnect-demo
npm init -y
npm install socket.io express
```

Create `server.js`:

```javascript
import express from 'express';
import { createServer } from 'http';
import { Server } from 'socket.io';
import { fileURLToPath } from 'url';
import path from 'path';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const app = express();
const httpServer = createServer(app);

const io = new Server(httpServer, {
  connectionStateRecovery: {
    maxDisconnectionDuration: 2 * 60 * 1000, // 2 minutes
    skipMiddlewares: true,
  }
});

app.get('/', (req, res) => {
  res.sendFile(path.join(__dirname, 'index.html'));
});

let messageId = 0;

// Push a counter event every second
setInterval(() => {
  messageId++;
  io.emit('tick', { id: messageId, time: Date.now() });
  console.log(`[server] emitted tick #${messageId}`);
}, 1000);

io.on('connection', (socket) => {
  if (socket.recovered) {
    console.log(`[server] socket ${socket.id} RECOVERED — resuming from offset`);
  } else {
    console.log(`[server] socket ${socket.id} NEW connection`);
  }

  socket.on('disconnect', (reason) => {
    console.log(`[server] socket ${socket.id} disconnected: ${reason}`);
  });
});

httpServer.listen(3000, () => {
  console.log('[server] listening on http://localhost:3000');
});
```

Add `"type": "module"` to `package.json`.

### 2. Create the client

Create `index.html`:

```html
<!DOCTYPE html>
<html>
<head><title>Reconnect Demo</title></head>
<body>
  <h2>Tick log</h2>
  <div id="status">connecting...</div>
  <ul id="log"></ul>

  <script src="/socket.io/socket.io.js"></script>
  <script>
    const socket = io({
      reconnectionDelay: 1000,        // start at 1 s
      reconnectionDelayMax: 10000,    // cap at 10 s
      randomizationFactor: 0.5,       // ±50% jitter
      reconnectionAttempts: Infinity,
    });

    const statusEl = document.getElementById('status');
    const logEl = document.getElementById('log');
    let lastId = 0;

    function addEntry(text, color = 'black') {
      const li = document.createElement('li');
      li.textContent = text;
      li.style.color = color;
      logEl.prepend(li);
    }

    socket.on('connect', () => {
      if (socket.recovered) {
        statusEl.textContent = `RECOVERED (id: ${socket.id})`;
        statusEl.style.color = 'green';
        addEntry(`[reconnect] RECOVERED — replaying buffered events`, 'green');
      } else {
        statusEl.textContent = `CONNECTED — NEW session (id: ${socket.id})`;
        statusEl.style.color = 'blue';
        addEntry(`[reconnect] NEW session — last seen id: ${lastId}`, 'blue');
      }
    });

    socket.on('disconnect', (reason) => {
      statusEl.textContent = `DISCONNECTED: ${reason}`;
      statusEl.style.color = 'red';

      if (socket.active) {
        addEntry(`[disconnect] ${reason} — will auto-reconnect`, 'orange');
      } else {
        addEntry(`[disconnect] ${reason} — FATAL, manual reconnect needed`, 'red');
      }
    });

    socket.io.on('reconnect_attempt', (attempt) => {
      addEntry(`[backoff] reconnect attempt #${attempt}`, 'gray');
    });

    socket.io.on('reconnect', (attempt) => {
      addEntry(`[backoff] reconnected after ${attempt} attempt(s)`, 'green');
    });

    socket.io.on('reconnect_failed', () => {
      addEntry('[backoff] gave up reconnecting', 'red');
    });

    socket.on('tick', ({ id, time }) => {
      const gap = id - lastId - 1;
      if (gap > 0) {
        addEntry(`[warn] gap of ${gap} missed ticks (${lastId + 1}–${id - 1})`, 'red');
      }
      lastId = id;
      addEntry(`tick #${id} @ ${new Date(time).toISOString()}`);
    });
  </script>
</body>
</html>
```

### 3. Run the server and observe normal behavior

```bash
node server.js
```

Open `http://localhost:3000`. Tick events stream in, each with sequential IDs, no gaps logged.

### 4. Simulate a server bounce

In the terminal running the server, press `Ctrl+C`. Watch the browser:

- The status changes to `DISCONNECTED: transport close`.
- The `socket.active` check logs "will auto-reconnect".
- Reconnect attempt entries appear, staggered (not at exact 1 s intervals — the jitter is working).

Restart the server immediately (`node server.js`). Watch the browser:

- If the reconnect happens within 2 minutes and CSR is active: status shows `RECOVERED`, all buffered ticks arrive, **no gap is logged** even though the server was down for several seconds.
- If CSR fails (e.g., server was down longer than `maxDisconnectionDuration`): status shows `NEW session`, and the gap warning fires listing the missed tick IDs.

### 5. Force a longer outage to see CSR fail gracefully

Stop the server and wait more than 2 minutes before restarting. When the client reconnects it gets `socket.recovered === false`. In a production app this is where your catch-up query fires.

### 6. Simulate the thundering herd (observe vs. fix)

Open 20 browser tabs all pointed at `http://localhost:3000`. Restart the server. Watch the server log — the `[server] socket ... NEW connection` entries do NOT all arrive simultaneously. They trickle in across several seconds, spread by jitter. If you temporarily set `randomizationFactor: 0` in the client, the entries cluster visibly. Set it back.

### 7. Confirm fatal disconnect does not auto-reconnect

Add a route to the server:

```javascript
app.get('/kick', (req, res) => {
  io.disconnectSockets(); // server-initiated disconnect for all sockets
  res.send('kicked all sockets');
});
```

Visit `http://localhost:3000/kick` in another tab. In the main tab, the reason is `io server disconnect`, `socket.active` is `false`, and no reconnect attempts appear — the client is waiting for a deliberate `socket.connect()` call.

---

## Produce the artifact

This is the decision template you fill in for any Socket.IO service that needs reliable reconnection behavior. Write it as a comment block at the top of your server's Socket.IO initialization.

```javascript
/**
 * RECONNECTION & STATE RECOVERY DECISION RECORD
 *
 * Client-side backoff settings (io() options):
 *   reconnectionDelay:        1000  ms  (initial delay before first retry)
 *   reconnectionDelayMax:     5000  ms  (ceiling — tune up if your cluster recovers slowly)
 *   randomizationFactor:      0.5       (NEVER set to 0 in production)
 *   reconnectionAttempts:     Infinity  (or a finite number + user-visible error UI)
 *   timeout:                  20000 ms  (how long before an attempt is declared failed)
 *
 * Server-side Connection State Recovery:
 *   enabled:                  YES / NO
 *   reason if NO:             [ adapter doesn't support it / feature was added after deploy /
 *                               high connection count makes buffering cost unacceptable ]
 *   maxDisconnectionDuration: ______ ms  (how long to buffer — consider your p99 restart time)
 *   skipMiddlewares:          YES / NO
 *   adapter support confirmed: YES / NO  (check docs for your adapter before enabling)
 *
 * Fallback re-sync strategy (for socket.recovered === false):
 *   [ manual catch-up query / client re-subscribes to current state / accept data loss ]
 *   client-side offset persisted: YES / NO (and where: memory / localStorage / DB)
 *
 * Fatal disconnect handling (socket.active === false):
 *   reason for fatal disconnect:   [ server auth rejection / deliberate kick / client nav away ]
 *   recovery action:               [ token refresh + socket.connect() / redirect to login /
 *                                    show reconnect button / nothing ]
 *
 * Idempotency:
 *   event handlers that have side effects: [ list them ]
 *   dedup strategy for each:              [ check persisted offset / DB upsert / none needed ]
 *
 * Thundering herd estimate:
 *   peak connected clients:   ______
 *   server connections/sec capacity: ______
 *   expected reconnect spread with current jitter: ______ seconds
 *   acceptable? YES / NO
 */

const io = new Server(httpServer, {
  connectionStateRecovery: {
    maxDisconnectionDuration: 2 * 60 * 1000,
    skipMiddlewares: true,
  }
});
```

Fill this in before shipping a realtime feature. The goal is to make every blank explicit — "we accept data loss on reconnect" is a legitimate answer if it is intentional.

---

## Pitfalls

**Setting `randomizationFactor: 0` for "predictable" reconnect timing.**
Result: every client retries at identical intervals. A 10,000-client reconnect storm hits the server in synchronized waves. Fix: leave `randomizationFactor` at 0.5 or increase it. There is no production scenario where synchronous reconnect is preferable.

**Enabling CSR without checking adapter support.**
Result: `connectionStateRecovery` is silently ignored or throws, depending on the adapter version. Clients always get `socket.recovered === false` even for brief drops. Fix: check the adapter's changelog before enabling CSR on any multi-node deployment. The Redis Adapter explicitly documents CSR support; verify the version requirement.

**Setting `maxDisconnectionDuration: Infinity`.**
The Socket.IO docs call this out explicitly: do not do it. The server buffers all events for every disconnected session indefinitely, leaking memory until the process dies. Fix: pick a value based on your typical deployment downtime (e.g., rolling restarts take 30 s, blue/green flips take 60 s; set it to 2–5 minutes with headroom).

**Not handling `socket.recovered === false`.**
Result: clients silently miss events that occurred during the gap. This is the most common production bug with CSR — engineers enable the feature, test with short disconnects, and assume it always works. Fix: always implement the fallback re-sync path. Treat CSR as an optimization on top of a correct re-sync, not a replacement for one.

**Calling `socket.disconnect()` when you mean "reconnect with refreshed token".**
`socket.disconnect()` triggers `io client disconnect`, which sets `socket.active` to `false` and stops the reconnect loop. The client is now permanently disconnected until `socket.connect()` is called. Fix: when rotating tokens under a live connection, update `socket.auth` and call `socket.connect()` directly rather than disconnect+connect manually, or set the new token via `socket.auth = { token: newToken }` before calling `socket.connect()`.

**Reacting to `reconnect` on the Socket when you should react to `connect`.**
The `reconnect` event fires on `socket.io` (the Manager), not on the Socket. The `connect` event on the Socket fires for both initial connections and successful reconnects. The canonical place to check `socket.recovered` and do catch-up logic is inside `socket.on('connect', ...)`, not on the Manager's `reconnect` event. Mixing these up leads to race conditions where the catch-up fires before the socket is fully connected.

**Trusting the client's `serverOffset` without validation.**
In the fallback re-sync pattern, the client sends its last-seen event ID. If an attacker sends an offset of 0, they get the entire event history. Fix: validate that the offset is within an acceptable range and that the requesting identity is authorized to receive events in that history.

**Forgetting that CSR does not help if the server crashed before emitting.**
If an event was generated but the server crashed before it got into the CSR buffer, CSR cannot recover it. CSR is a best-effort buffer of what was emitted, not a write-ahead log. For true at-least-once delivery, you need durable persistence — covered in Rung 9.

---

## Terms used

- **Reconnect loop**: The automatic cycle the Socket.IO Manager runs after a disconnect, attempting new connections at increasing intervals until success or exhaustion of `reconnectionAttempts`.
- **Exponential backoff**: A retry strategy where the delay doubles with each failed attempt, preventing continuous hammering of an unavailable server.
- **Jitter**: Randomness added to the backoff delay so that many clients do not retry at exactly the same moment. Controlled by `randomizationFactor`.
- **Thundering herd**: A failure mode where many clients simultaneously hammer a recovering server, potentially preventing it from recovering at all.
- **`randomizationFactor`**: A Manager option (default `0.5`) that spreads the computed delay by ±50%, introducing jitter. Setting it to 0 disables jitter.
- **`socket.active`**: A client-side boolean on the Socket; `true` means the Manager will auto-reconnect; `false` means the disconnect was deliberate and requires a manual `socket.connect()` call.
- **`socket.recovered`**: A client-side boolean set to `true` on the `connect` event if Connection State Recovery successfully restored the session and replayed missed events.
- **Connection State Recovery (CSR)**: An opt-in Socket.IO v4.6.0+ server feature that buffers events per socket during disconnection and replays them on reconnect within a configured time window.
- **`maxDisconnectionDuration`**: The CSR setting that controls how long (in ms) the server retains a disconnected session's buffered events. Do not set to `Infinity`.
- **`skipMiddlewares`**: A CSR option that bypasses the socket middleware chain when a session is successfully recovered, avoiding redundant auth work.
- **Session ID**: An internal identifier (separate from the socket's public ID) that CSR uses to match a reconnecting client to its buffered state.
- **Offset**: A monotonically increasing identifier attached to events, used by the client to tell the server "I last received event N; send me everything after that."
- **Idempotency**: The property of an operation where applying it multiple times produces the same result as applying it once — critical for event handlers that may receive duplicate events due to reconnect races.
- **Fatal disconnect**: A disconnect with reason `io server disconnect` or `io client disconnect`, where `socket.active` is `false` and the reconnect loop does not run automatically.
- **Non-fatal disconnect**: A disconnect caused by network conditions (`transport close`, `transport error`, `ping timeout`), where `socket.active` is `true` and the Manager handles retry automatically.

---

## Going deeper

**Read next:**
- [Socket.IO Connection State Recovery docs](https://socket.io/docs/v4/connection-state-recovery) — the canonical reference, including the database-backed fallback tutorial.
- [Socket.IO Tutorial Step 6 and 7](https://socket.io/docs/v4/tutorial/step-6) — the official walkthrough that shows CSR alongside the manual offset fallback pattern side by side.
- [Socket.IO Client Options](https://socket.io/docs/v4/client-options/) — the full Manager option reference; search `reconnection` to see every tunable.
- AWS Architecture Blog on exponential backoff and jitter — "Exponential Backoff And Jitter" (AWS) explains full jitter, equal jitter, and decorrelated jitter in depth, with empirical comparisons.

**Practice:**
- Wire up 100 simulated clients (Node.js `socket.io-client` in a loop) and measure reconnect spread at different `randomizationFactor` values. Plot the histogram.
- Enable CSR with a 30-second `maxDisconnectionDuration`, then measure what happens when a rolling restart takes 45 seconds — which clients recover, which fall back.
- Add a persistent offset to localStorage and verify that even a full browser refresh after a long outage results in no missed events via the catch-up query.

**Bridge to Rung 8 — Scaling Out: Adapters, Redis, and Sticky Sessions:**
Everything in this rung assumed a single server. Once you add a second node, the CSR session buffer lives only on the node that held the original connection, rooms are in-memory per-node, and a load balancer may send the reconnecting client to the wrong node. Rung 8 breaks that assumption open: the Redis Adapter makes cross-node room broadcasting work, sticky sessions keep Engine.IO's polling handshake on the right node, and you will see exactly what breaks — and how — when affinity is absent.
