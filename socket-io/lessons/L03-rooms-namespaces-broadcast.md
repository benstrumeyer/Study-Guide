# Rooms, Namespaces, and Broadcasting
> **Route to the right clients**: Socket.IO's namespaces and rooms let you fan out events to exactly the subset of connections you intend — no manual socket-list bookkeeping required.

**Tier:** Novice  ·  **Lesson handle:** Build a multi-room app where a socket joins/leaves rooms at runtime and messages fan out to exactly the right subset — one room, several rooms, everyone-but-me — with zero cross-room leakage.

---

## Intuition

Picture a large convention center. The building itself is one structure, but it is divided into halls — Hall A (gaming), Hall B (art), Hall C (music). Every attendee enters through the same front door, but once inside they wander into whichever halls interest them. An announcement over the Hall B intercom is heard by everyone in Hall B and nobody in Hall A or C. An attendee can stand in two halls at once if the doors are open between them. And the convention center staff can send a building-wide announcement that reaches every hall simultaneously.

That metaphor maps directly onto Socket.IO:

| Convention center concept | Socket.IO concept |
|---|---|
| The building's one address | A single Socket.IO server (one TCP port) |
| Separate halls with different staff and rules | **Namespaces** — `/`, `/chat`, `/admin` |
| Sub-sections within a hall ("table 12", "VIP lounge") | **Rooms** — arbitrary string labels |
| An attendee moving between sub-sections | `socket.join()` / `socket.leave()` |
| Hall-PA announcement excluding one speaker | `socket.to("room").emit()` |
| Building-wide announcement | `io.emit()` |

The critical fact to internalize now — it will become load-bearing in rung 8 — is that rooms are **server-side, in-memory data structures**. They exist only in the process that created them. No client ever "knows" it is in a room; that fact lives exclusively in the server's `Adapter`. This feels like a detail until you add a second server process and watch broadcasts silently fail because server B has no record of the room memberships that server A maintains.

---

## What's actually happening

### Namespaces

A **namespace** is a named communication channel multiplexed over the shared Engine.IO connection. The default namespace is `/`; you declare others with `io.of("/chat")`. When a client calls `io("/chat")` it is still using the same underlying WebSocket (or HTTP long-poll) transport — it just prefixes all its packets with the namespace identifier.

Namespaces matter for three reasons:

1. **Middleware isolation.** You can require auth tokens only on `/admin`, while `/public` allows anonymous connections. Middleware registered on one namespace does not run for another.
2. **Event handler isolation.** A `connection` listener on `io.of("/chat")` only fires for clients that explicitly connect to `/chat`.
3. **Adapter isolation.** Each namespace gets its own `Adapter` instance (and therefore its own room map). This means `io.of("/chat").to("room1")` is completely distinct from `io.of("/game").to("room1")` — same room name, different namespace, no interference.

You can also declare **dynamic namespaces** using a regex: `io.of(/^\/document-\d+$/)`. Socket.IO creates a new namespace instance on demand for each matching path. This is useful for per-document or per-tenant channels without enumerating every path up front. The `cleanupEmptyChildNamespaces` server option (disabled by default) will tear down a dynamic namespace when its last socket disconnects, preventing unbounded memory growth.

### Rooms

A **room** is just a string label tracked by the `Adapter`. Internally, the in-memory Adapter stores two `Map` structures:

```
rooms: Map<roomName, Set<socketId>>
sids:  Map<socketId, Set<roomName>>
```

`socket.join("room1")` adds `socket.id` to `rooms.get("room1")` and adds `"room1"` to `sids.get(socket.id)`. That is the entire implementation. There is no handshake, no packet to the client, no persistence — it is a synchronous, in-process map mutation.

Because of this, rooms have several properties worth knowing:

- **The implicit room.** Every socket is automatically placed into a room whose name equals its own `socket.id`. This is how you send a private message to a specific client: `socket.to(targetSocketId).emit(...)`. You are targeting that socket's private room.
- **`socket.rooms`.** The `Socket` object exposes a `Set<string>` of every room the socket currently occupies. Always includes the socket's own ID room.
- **Auto-leave on disconnect.** When a socket disconnects, Socket.IO automatically removes it from all rooms. You do not need to call `socket.leave()` in a `disconnect` handler — though doing so explicitly before an intentional leave (e.g., a user leaving a chat room) is correct and readable.
- **No limit on membership.** A socket can be in any number of rooms simultaneously. A room can contain any number of sockets. There is no enforced capacity (the practical limit is memory and iteration cost at broadcast time).

### Broadcasting targets

Socket.IO v4 uses a modifier chain to express "who gets this event". The base objects you chain from are `io` (the server — includes sender) and `socket` (a connected socket — excludes sender by default).

| Expression | Who receives it |
|---|---|
| `io.emit("evt", data)` | Every connected socket in the default namespace |
| `io.to("room1").emit(...)` | Every socket in `room1` (including the emitting socket if it's in that room) |
| `socket.emit("evt", data)` | Only this socket itself |
| `socket.to("room1").emit(...)` | Every socket in `room1` **except** `socket` |
| `socket.broadcast.emit(...)` | Every socket in the namespace **except** `socket` |
| `io.to("room1").to("room2").emit(...)` | Union of `room1` and `room2` (no duplicates) |
| `io.to(["room1","room2"]).emit(...)` | Same — array form is equivalent |
| `io.except("room1").emit(...)` | Everyone **not** in `room1` |
| `socket.to("room1").except("room2").emit(...)` | In `room1`, not in `room2`, not `socket` |

In Socket.IO v4, calling `io.to()` returns an **immutable instance** — it does not mutate the server object. This fixed a subtle v3 bug where re-using a `const target = io.to("room1")` reference would accumulate modifiers across calls.

You can also target individual sockets by their ID (since ID == room name): `io.to(socket.id).emit(...)`.

### The Adapter contract

All room state — `rooms`, `sids` — is owned by the `Adapter` interface. The default implementation is the `InMemoryAdapter`. Swapping in `socket.io-redis` or `socket.io-postgres` replaces this implementation with one that synchronizes state across multiple server processes. The API you write against (`socket.join`, `io.to(...).emit`) stays identical — only the adapter changes. This is the seam that rung 8 exploits to make horizontal scaling work.

---

## The workflow (copy this)

The following procedure builds a complete multi-room demo from scratch. You need Node.js installed and nothing else.

### 1. Bootstrap

```bash
mkdir rooms-demo && cd rooms-demo
npm init -y
npm install socket.io
```

### 2. Write the server (`server.js`)

```js
import { createServer } from "node:http";
import { Server } from "socket.io";

const httpServer = createServer();
const io = new Server(httpServer, {
  cors: { origin: "*" }  // permissive for local dev only
});

// --- Default namespace ("/") ---
io.on("connection", (socket) => {
  console.log(`[/] connected  id=${socket.id}`);

  // Client asks to join a named room
  socket.on("join", (roomName, ack) => {
    socket.join(roomName);
    console.log(`  ${socket.id} joined "${roomName}"  rooms=${[...socket.rooms]}`);
    ack?.({ joined: roomName, current: [...socket.rooms] });
  });

  // Client asks to leave a named room
  socket.on("leave", (roomName, ack) => {
    socket.leave(roomName);
    console.log(`  ${socket.id} left  "${roomName}"  rooms=${[...socket.rooms]}`);
    ack?.({ left: roomName, current: [...socket.rooms] });
  });

  // Client sends a message to a specific room; sender is excluded
  socket.on("message:room", ({ room, text }) => {
    socket.to(room).emit("message", { from: socket.id, room, text });
    console.log(`  ${socket.id} → room "${room}": ${text}`);
  });

  // Client broadcasts to ALL rooms it occupies (except its own ID room)
  socket.on("message:all-my-rooms", ({ text }) => {
    const myRooms = [...socket.rooms].filter(r => r !== socket.id);
    if (myRooms.length === 0) return;
    socket.to(myRooms).emit("message", { from: socket.id, rooms: myRooms, text });
    console.log(`  ${socket.id} → rooms ${myRooms}: ${text}`);
  });

  // Server-initiated: push to a specific room from outside the event handler
  // (handy for cron jobs, webhooks, etc.)
  socket.on("admin:push", ({ room, text }) => {
    io.to(room).emit("admin", { text });  // io.to includes sender
  });

  socket.on("disconnect", (reason) => {
    console.log(`[/] disconnected  id=${socket.id}  reason=${reason}`);
    // No manual leave needed — adapter cleans up automatically
  });
});

// --- Chat namespace ("/chat") ---
const chat = io.of("/chat");

chat.on("connection", (socket) => {
  console.log(`[/chat] connected  id=${socket.id}`);

  socket.on("join", (roomName) => socket.join(roomName));

  socket.on("message", ({ room, text }) => {
    // Broadcast to room on /chat — completely isolated from default namespace rooms
    socket.to(room).emit("message", { from: socket.id, room, text });
  });
});

httpServer.listen(3000, () => console.log("listening on :3000"));
```

### 3. Write a quick test harness (`client-test.mjs`)

This is a Node-side smoke test using `socket.io-client` — no browser needed.

```bash
npm install socket.io-client
```

```js
// client-test.mjs
import { io } from "socket.io-client";

const A = io("http://localhost:3000");
const B = io("http://localhost:3000");
const C = io("http://localhost:3000");

// Helper: promise-wrapped ack
const joinRoom = (sock, room) =>
  new Promise(res => sock.emit("join", room, res));

// Each socket listens for messages
[A, B, C].forEach((s, i) => {
  s.on("message", (data) => {
    console.log(`  socket-${["A","B","C"][i]} received:`, data);
  });
});

A.on("connect", async () => {
  // Put A and B in "room-1", only B in "room-2", C in neither
  await joinRoom(A, "room-1");
  await joinRoom(B, "room-1");
  await joinRoom(B, "room-2");

  // A sends to room-1 — B should receive, C should not, A itself should not
  console.log("\n--- A sends to room-1 (B receives, C silent) ---");
  A.emit("message:room", { room: "room-1", text: "hello room-1" });

  await new Promise(r => setTimeout(r, 200));

  // B sends to all its rooms (room-1 and room-2) — A receives (in room-1)
  console.log("\n--- B broadcasts to all its rooms (A receives, C silent) ---");
  B.emit("message:all-my-rooms", { text: "hi everyone I know" });

  await new Promise(r => setTimeout(r, 200));

  // Verify no cross-room leakage: C emits to room-2 — only B should receive
  await joinRoom(C, "room-2");
  console.log("\n--- C sends to room-2 (B receives, A silent) ---");
  C.emit("message:room", { room: "room-2", text: "room-2 only" });

  await new Promise(r => setTimeout(r, 200));

  process.exit(0);
});
```

### 4. Run it

Terminal 1:
```bash
node --input-type=module < server.js   # or: node server.js (if package.json has "type":"module")
```

Terminal 2:
```bash
node client-test.mjs
```

Expected output in terminal 2:
```
--- A sends to room-1 (B receives, C silent) ---
  socket-B received: { from: '...', room: 'room-1', text: 'hello room-1' }

--- B broadcasts to all its rooms (A receives, C silent) ---
  socket-A received: { from: '...', rooms: ['room-1','room-2'], text: 'hi everyone I know' }

--- C sends to room-2 (B receives, A silent) ---
  socket-B received: { from: '...', room: 'room-2', text: 'room-2 only' }
```

C never sees a message it should not. A never sees the room-2 message. This is your proof of correct fan-out.

### 5. Verify namespace isolation

Add a `/chat` client and confirm its room-scoped messages do not reach the default namespace, even when both use the same room name string.

```js
const chatSocket = io("http://localhost:3000/chat");
chatSocket.on("connect", async () => {
  chatSocket.emit("join", "room-1");
  chatSocket.emit("message", { room: "room-1", text: "chat-only message" });
  // Default namespace sockets A/B/C should receive nothing
});
```

---

## Produce the artifact

Below is the skeleton you fill in to prove this rung. The comments mark what you are demonstrating at each step.

```js
// ARTIFACT: rooms-demo/server.js
// Fill in each TODO to complete the multi-room fan-out proof.

import { createServer } from "node:http";
import { Server } from "socket.io";

const io = new Server(createServer().listen(3000));

io.on("connection", (socket) => {

  // TODO 1: Handle a "join" event.
  // socket.join(roomName); then ack with current socket.rooms
  socket.on("join", (roomName, ack) => {
    /* ... */
  });

  // TODO 2: Handle a "leave" event.
  // socket.leave(roomName); then ack with current socket.rooms
  socket.on("leave", (roomName, ack) => {
    /* ... */
  });

  // TODO 3: Handle "message:to-room".
  // Use socket.to(room).emit(...) — sender excluded.
  socket.on("message:to-room", ({ room, text }) => {
    /* ... */
  });

  // TODO 4: Handle "message:multi-room".
  // Accept an array of room names; emit to their union. Sender excluded.
  // Hint: io.to(arrayOfRooms).emit(...) or chain .to() calls.
  socket.on("message:multi-room", ({ rooms, text }) => {
    /* ... */
  });

  // TODO 5: Handle "message:broadcast".
  // Send to everyone in the namespace except this socket.
  // Hint: socket.broadcast.emit(...)
  socket.on("message:broadcast", ({ text }) => {
    /* ... */
  });

  // TODO 6: Inspect current membership.
  // Emit back the list of rooms this socket is in (excluding its own ID room).
  socket.on("rooms:list", (ack) => {
    /* ... */
  });

});

// TODO 7: Add a second namespace "/presence".
// On connection, auto-join a "lobby" room.
// Emit a "user:joined" event to the lobby room (excluding the joiner).
// On disconnect, emit "user:left" to lobby.
const presence = io.of("/presence");
presence.on("connection", (socket) => {
  /* ... */
});
```

**Verification checklist:**

- [ ] Message sent to `room-1` reaches sockets in `room-1` and no others
- [ ] Message sent to `["room-1","room-2"]` reaches the union, no duplicates
- [ ] `socket.broadcast.emit` reaches all connected sockets except sender
- [ ] `/presence` namespace "user:joined" does not appear in default namespace listeners
- [ ] After `socket.leave("room-1")`, further messages to `room-1` are not received
- [ ] After disconnect, no ghost membership (reconnect and inspect `adapter.rooms`)

---

## Pitfalls

### 1. Confusing `socket.to()` and `io.to()`

**Problem:** You use `io.to("room").emit(...)` expecting the sender to be excluded, as with `socket.to()`.

**Reality:** `io.to("room").emit(...)` sends to **all** sockets in the room, including the one that triggered the handler. `socket.to("room").emit(...)` excludes the sender.

**Fix:** Use `socket.to(room)` when the emitting socket is a participant in the conversation and should not receive its own echo. Use `io.to(room)` for server-initiated pushes (cron jobs, webhooks, admin commands) where there is no "sender" to exclude.

---

### 2. Treating the room name as a client-side concept

**Problem:** You expect that calling `socket.join("room1")` on the server causes the client to know it is in `room1`. You attempt to read the room list from client code.

**Reality:** The client has no concept of rooms. Room membership is entirely server-side state. The client only sees events emitted to it.

**Fix:** If the client needs to know its own room membership (e.g., to display a UI), emit an explicit event back to that socket after joining: `socket.emit("rooms:updated", [...socket.rooms])`.

---

### 3. Forgetting the implicit socket-ID room

**Problem:** You do `socket.join(socket.id)` manually, creating a room with the same name as the already-existing implicit room — or you iterate `socket.rooms` and are surprised to find a room named with a UUID.

**Reality:** Every socket is automatically placed in a room named `socket.id` at connection time. This is intentional — it is the mechanism behind `io.to(targetSocketId).emit(...)`.

**Fix:** When iterating `socket.rooms` to find "user-defined" rooms, filter out the entry equal to `socket.id`: `[...socket.rooms].filter(r => r !== socket.id)`.

---

### 4. Leaking memory with dynamic namespaces

**Problem:** You use `io.of(/^\/doc-\d+$/)` and create thousands of document namespaces over time. Old ones are never cleaned up. Process memory grows unboundedly.

**Reality:** By default, dynamic child namespaces are never destroyed, even when empty.

**Fix:** Enable `cleanupEmptyChildNamespaces: true` in `new Server(httpServer, { cleanupEmptyChildNamespaces: true })`. This destroys the namespace (and closes its adapter) when the last socket disconnects from it.

---

### 5. Assuming rooms survive across reconnects

**Problem:** A client disconnects and reconnects. You expect it to still be in the rooms it was in before.

**Reality:** Disconnection removes the socket from all rooms. Reconnection creates a brand new socket with a new `socket.id`. The old room memberships are gone.

**Fix:** On `connect` (or `connect_error` → reconnect cycle), the client should re-emit whatever `join` events are needed to restore its logical room memberships. The server can assist: store the user's intended rooms in a session or database and re-join on reconnect. This pattern — "restore state after reconnect" — is explored in depth at rung 7.

---

### 6. Cross-node fan-out silently fails

**Problem:** You deploy two Node processes behind a load balancer. A socket connected to node A joins "room-live". A socket connected to node B emits to "room-live". Node B has no sockets in that room in its local `InMemoryAdapter`. The event is silently dropped for node A's socket.

**Reality:** Rooms are in-memory state on a single process. They do not automatically replicate to other processes.

**Fix (preview):** You need an `Adapter` that synchronizes room state across nodes — typically `@socket.io/redis-adapter`. This is the subject of rung 8. The fix here is awareness: introduce this failure mode in development by running two server instances and observing the silent drop before you ever deploy. Do not assume a single-server mental model when designing a feature that will scale.

---

### 7. Using `.to()` with a stale reference in v3 code (fixed in v4)

**Problem:** Old code does `const broadcaster = io.to("room1")` and then calls `broadcaster.emit(...)` multiple times, or uses it after changing rooms. In Socket.IO v3, `.to()` mutated the server object, so stale references accumulated modifiers.

**Reality:** Socket.IO v4 returns an **immutable** instance from `.to()`. Each call creates a fresh modifier chain. The v3 mutation bug is gone.

**Fix:** Just use `io.to("room1").emit(...)` inline. There is no reason to cache the result of `.to()`. If you are migrating v3 code, be aware that `io.to()` returning a new object is intentional, not a regression.

---

## Terms used

- **Namespace** — A named channel multiplexed over the same underlying connection. Declared with `io.of("/name")` on the server and `io("/name")` on the client. Has its own event handlers, middleware pipeline, and Adapter instance.

- **Default namespace** — The namespace at path `/`. Every `io.on("connection", ...)` and `socket.emit(...)` call without an explicit namespace targets this one.

- **Dynamic namespace** — A namespace matched by a regex (`io.of(/pattern/)`) rather than a literal string. Instantiated on demand when a client connects to a matching path.

- **Room** — A server-side string label used to group sockets for broadcast targeting. Created implicitly by the first `socket.join(name)` call; destroyed implicitly when empty. Lives only in the `Adapter` of its namespace.

- **Implicit room** — The room automatically created for each socket, named with that socket's `socket.id`. Enables direct private messaging by ID.

- **`socket.join(room)`** — Adds the calling socket to the named room. Synchronous in the in-memory adapter. Returns a Promise in adapters that involve async I/O (e.g., Redis).

- **`socket.leave(room)`** — Removes the calling socket from the named room. Called automatically on disconnect for all rooms.

- **`socket.rooms`** — A `Set<string>` on the `Socket` object containing every room name this socket currently occupies (always includes `socket.id`).

- **`io.to(room)` / `io.to([rooms])`** — Sets a broadcast modifier targeting the named room(s). Includes all sockets in those rooms (no sender exclusion — there is no "sender" on `io`). Returns an immutable object in v4.

- **`socket.to(room)`** — Same as `io.to(room)` but excludes `socket` from the recipients.

- **`socket.broadcast`** — Modifier that targets all sockets in the namespace except `socket` itself. Equivalent to `socket.to(namespaceRooms).except(socket.id)` conceptually.

- **`.except(room)`** — Modifier that excludes all sockets in the given room(s) from the broadcast. Can be chained: `io.to("room1").except("room2").emit(...)`.

- **`Adapter`** — The pluggable component responsible for tracking room memberships and routing broadcasts. The default is `InMemoryAdapter`. Swapping to `@socket.io/redis-adapter` or `@socket.io/postgres-adapter` enables multi-node broadcasting.

- **`InMemoryAdapter`** — The default Adapter. Stores `rooms` and `sids` as in-process `Map` objects. Fast, zero-dependency, but scoped to a single OS process.

- **Fan-out** — The act of delivering one event to multiple sockets simultaneously. Room broadcasts are a fan-out operation.

- **Cross-room leakage** — The failure mode where an event intended for one room is inadvertently received by sockets in a different room. The proof artifact in this lesson is designed to confirm there is none.

---

## Going deeper

**What to read:**

- [Socket.IO v4 Rooms docs](https://socket.io/docs/v4/rooms/) — the canonical reference for join/leave, broadcast modifiers, and the `rooms` / `sids` internals.
- [Socket.IO v4 Namespaces docs](https://socket.io/docs/v4/namespaces/) — covers dynamic namespaces, `cleanupEmptyChildNamespaces`, and per-namespace middleware registration.
- [Socket.IO v4 Server API](https://socket.io/docs/v4/server-api/) — the full modifier chain reference: `.to()`, `.except()`, `.volatile()`, `.compress()`, `.local()`, and their combinations.

**What to practice:**

1. Build a basic presence system: on join, emit `user:joined` to the room with the current member count; on leave/disconnect, emit `user:left`. This forces you to handle both explicit leave and implicit disconnect-cleanup.
2. Implement "rooms-by-prefix" using dynamic namespaces (`/doc-<id>`) and compare the API ergonomics against using a single namespace with a room named `doc-<id>`. You will feel the tradeoff between namespace overhead and room simplicity.
3. Deliberately reproduce cross-node failure: run `server.js` on two ports, connect socket A to port 3000 and socket B to port 3001, join both to "room-1" (in each server's local adapter), and try to broadcast from A to "room-1" — B will not receive it. Write down exactly why before looking at rung 8.

**Bridge to rung 4:**

You have now used rooms and namespaces as application-level abstractions. But you have been treating the connection itself as a black box — something that just "connects." Rung 4 opens that box: how does the connection actually get established? What happens before the first `connection` event fires? What is Engine.IO, and why does Socket.IO spend the first few messages on HTTP polling before switching to WebSocket? Understanding the transport layer will sharpen your mental model of what the `connect`, `connect_error`, and `disconnect` lifecycle events actually mean.
