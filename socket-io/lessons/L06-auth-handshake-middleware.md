# Auth, Handshake, and Middleware
> **Treat the connection as an attack surface**: wire authentication into the handshake, authorization into middleware, and design for tokens that expire under a connection that may live for hours.

**Tier:** Advanced  ·  **Lesson handle:** Implement connection-time auth via handshake middleware that rejects bad tokens before connect, plus per-event authorization, and demonstrate a token-expiry strategy that survives a connection lasting longer than the token.

---

## Intuition

Think of a Socket.IO connection like a hotel key card.

When you check in at the front desk (the handshake), the staff verifies your identity — passport, credit card, reservation. If anything is wrong, you never get a room key. You are turned away at the desk, not after you have already wandered the halls.

Once you have the key card, the hotel does not re-verify your passport every time you use the elevator. But certain doors — the executive lounge, the safe-deposit vault — have their own readers that check whether your card is authorized for *that* level of access specifically. This is per-event (or per-room) authorization layered on top of the initial authentication.

Now add one more wrinkle the hotel analogy misses: in software, key cards expire. A connection established with a 15-minute JWT can keep transmitting events for hours after that token has expired — because Socket.IO only runs middleware at connection time, not on every subsequent packet. The token is checked at the door. After that, you're inside, and the door check is over.

This rung is about building the whole system: the front-desk check that cannot be bypassed, the per-door checks for sensitive operations, and the protocol for rekeying a guest who is still in the building when their card expires.

---

## What's Actually Happening

### The handshake and where auth lives

When a Socket.IO client connects, it performs an Engine.IO handshake — an HTTP request (polling or the upgrade prelude) that establishes session parameters. Socket.IO v4 adds an `auth` field to the client options. That field is a plain object (or a function that returns one) and is sent as part of the first HTTP request's body. On the server, it lands in `socket.handshake.auth`.

```
Client options: { auth: { token: "eyJ..." } }
                        ↓
     socket.handshake.auth.token  (server-side)
```

Critically, `socket.handshake.auth` is controlled by the *client*. Never trust it without verification. It is the credential being *claimed*, not the identity being *proven* — the verification step is your middleware's job.

### io.use() — the namespace middleware pipeline

`io.use(fn)` registers a middleware function that runs for every incoming socket before the `connection` event fires. The signature is:

```js
io.use((socket, next) => {
  // inspect socket.handshake.*
  // call next() to allow, or next(new Error("reason")) to reject
});
```

You can chain multiple middleware functions; they run in registration order. If any calls `next(err)`, the chain short-circuits: the client receives a `connect_error` event with the error message, and the connection is never established.

This is the rejection point you want for authentication. A socket that fails middleware never enters your application at all — it never triggers `connection`, never joins a room, never sees any event handlers.

**Namespace-scoped middleware** works identically but applies only to sockets connecting to a specific namespace:

```js
io.of("/admin").use((socket, next) => { ... });
```

### io.engine.use() — the HTTP-layer middleware

Socket.IO v4 also exposes `io.engine.use(fn)`, which accepts Express-style middleware `(req, res, next)` and runs at the raw HTTP level, before Socket.IO's own processing. This is the right place to run `passport.authenticate()` or any middleware that needs the full `req` object (e.g., session cookies). It fires on every HTTP request the Engine.IO layer receives, including the polling upgrade.

If you use `io.engine.use` for JWT verification via something like `passport-jwt`, you must guard it to run only on the first request of a session (before upgrade), otherwise it re-runs on every polling packet. The conventional check: skip if `req.query.sid` is already set (that signals an established session resuming).

### Middleware executes before connection is complete

An important timing detail: when your middleware is running, the socket is not yet connected. The `connection` event has not fired. If the client disconnects while your async middleware is still pending (e.g., waiting for a DB call to verify a token), the `disconnect` event will *not* fire on the server side. The socket simply vanishes. This matters for cleanup logic — do not rely on `disconnect` for sockets that never fully connected.

### Per-event authorization

Socket.IO has no built-in per-event middleware (unlike per-connection middleware). Authorization at the event level is application code: check inside the event handler, or write a small wrapper utility.

```js
socket.on("delete:post", requireRole("admin", async (postId) => {
  await deletePost(postId);
}));
```

The `requireRole` wrapper reads the role that was attached to `socket.data` during the connection middleware, and either proceeds or emits an error back to the client. This is the pattern — stash verified identity on `socket.data` at connect time, then interrogate it at event time.

### socket.data — your scratchpad for verified state

`socket.data` is a plain object attached to each socket, typed in TypeScript via generics. It is the sanctioned place to store whatever your authentication middleware proved:

```js
socket.data.userId = decoded.sub;
socket.data.role   = decoded.role;
```

Whatever ends up in `socket.data` came from *your server-side verification*, not from anything the client sent in a later message. Never let clients update `socket.data` directly.

### CORS and origin checks

Browser clients must pass the CORS preflight before a WebSocket upgrade can occur. Socket.IO's `cors` option wraps the `cors` npm package:

```js
const io = new Server(httpServer, {
  cors: {
    origin: ["https://app.example.com"],
    credentials: true          // required if you send cookies
  }
});
```

Two rules that bite people:
1. `origin: "*"` and `credentials: true` cannot coexist — browsers reject this. You must enumerate allowed origins.
2. CORS protects browser clients only. A raw `curl` or a malicious Node script ignores CORS entirely. CORS is a browser defense; your auth middleware is the real gate.

### Token expiry on long-lived connections

JWTs have an `exp` claim. If you issue a 15-minute access token, a client who connected at T=0 still has an active Socket.IO connection at T=30 minutes. The middleware that verified the token at T=0 does not re-run.

This is not a bug in Socket.IO; it is the nature of persistent connections. There are three main strategies:

**Strategy A — Disconnect and force reconnect on expiry.**
The server sets a timer when a socket connects, keyed to `token.exp - now`. When the timer fires, it disconnects the socket. The client's reconnection will present a fresh token (fetched via its normal HTTP auth flow) and the middleware runs again.

```js
io.use(async (socket, next) => {
  const decoded = await verifyToken(socket.handshake.auth.token);
  const msUntilExpiry = decoded.exp * 1000 - Date.now();
  setTimeout(() => socket.disconnect(true), msUntilExpiry);
  socket.data.userId = decoded.sub;
  next();
});
```

The downside: a disconnect interrupts any in-flight work. For chat or collaborative apps this matters. For dashboards or feeds it is usually acceptable.

**Strategy B — Client-driven token refresh via the auth callback.**
The `auth` option on the client can be a *function*. When Socket.IO reconnects (after a network drop or a server-initiated disconnect), it calls this function fresh, letting you supply a new token:

```js
// client
const socket = io({
  auth: (cb) => {
    cb({ token: localStorage.getItem("access_token") });
  }
});
```

The auth function is called every time a (re)connection attempt is made, so if the client has already refreshed its access token via a background `/token` HTTP call, the next Socket.IO connection automatically carries the new one.

**Strategy C — In-band token refresh events.**
The server emits a `"token:expired"` event to the client before the token actually expires (while it is still verifiable), the client fetches a new token and emits `"token:refresh"` back, and the server re-verifies and updates `socket.data`. This keeps the connection alive but requires an application-level protocol and careful handling of the window between expiry and refresh.

Strategy A is the simplest and most correct from a security standpoint. Strategy B works well when combined with A (clean reconnect uses fresh token automatically). Strategy C is used when disconnect cost is high and must be justified by that cost.

```mermaid
stateDiagram-v2
    [*] --> HandshakePending
    HandshakePending --> Rejected: middleware calls next with error
    HandshakePending --> Connected: middleware calls next with no error
    Connected --> TokenExpiringSoon: server schedules expiry timer
    TokenExpiringSoon --> Disconnected: timer fires, server disconnects socket
    Connected --> Disconnected: client or network drop
    Disconnected --> HandshakePending: client reconnects with fresh token
    Rejected --> [*]
```
*A socket is in exactly one of these states at a time — the middleware gate only runs on the transition into HandshakePending, never again for the life of the connection.*

---

## The Workflow (copy this)

This is a self-contained Node.js project demonstrating all three layers: handshake auth, per-event authorization, and token-expiry handling.

### 1. Initialize the project

```bash
mkdir socketio-auth-demo && cd socketio-auth-demo
npm init -y
npm install socket.io jsonwebtoken
```

### 2. Create the server — `server.js`

```js
import { createServer } from "http";
import { Server } from "socket.io";
import jwt from "jsonwebtoken";

const JWT_SECRET = "replace-with-env-var-in-production";

const httpServer = createServer();
const io = new Server(httpServer, {
  cors: {
    origin: ["http://localhost:3000"],
    credentials: true,
  },
});

// ── Helper: verify and decode a JWT ──────────────────────────────────────────
function verifyToken(token) {
  // Throws if invalid or expired
  return jwt.verify(token, JWT_SECRET);
}

// ── Middleware: authenticate every incoming socket ────────────────────────────
io.use((socket, next) => {
  const token = socket.handshake.auth?.token;

  if (!token) {
    return next(new Error("no token"));
  }

  let decoded;
  try {
    decoded = verifyToken(token);
  } catch (err) {
    return next(new Error("invalid token"));
  }

  // Stash verified identity on socket.data — never trust client-supplied identity
  socket.data.userId = decoded.sub;
  socket.data.role   = decoded.role ?? "user";

  // Strategy A: schedule disconnect when token expires
  const msUntilExpiry = decoded.exp * 1000 - Date.now();
  if (msUntilExpiry > 0) {
    const timer = setTimeout(() => {
      socket.emit("token:expired");          // warn client
      socket.disconnect(true);               // then disconnect
    }, msUntilExpiry);
    socket.on("disconnect", () => clearTimeout(timer)); // avoid leak
  } else {
    // Token is already expired at connect time — reject immediately
    return next(new Error("token expired"));
  }

  next();
});

// ── Per-event authorization helper ───────────────────────────────────────────
function requireRole(role, handler) {
  return function (...args) {
    if (this.data.role !== role) {
      // Last arg may be an ack callback
      const ack = typeof args[args.length - 1] === "function" ? args.pop() : null;
      if (ack) ack({ error: "forbidden" });
      else this.emit("error:forbidden", { event: "unknown" });
      return;
    }
    handler.apply(this, args);
  };
}

// ── Connection handler ────────────────────────────────────────────────────────
io.on("connection", (socket) => {
  console.log(`connected: userId=${socket.data.userId} role=${socket.data.role}`);

  // Any user can post a message
  socket.on("message:send", (payload, ack) => {
    io.to(payload.room).emit("message:new", {
      from:    socket.data.userId,
      content: payload.content,
    });
    if (typeof ack === "function") ack({ ok: true });
  });

  // Only admins can delete messages
  socket.on(
    "message:delete",
    requireRole.call(socket, "admin", (messageId, ack) => {
      console.log(`admin ${socket.data.userId} deleted message ${messageId}`);
      io.emit("message:deleted", { messageId });
      if (typeof ack === "function") ack({ ok: true });
    })
  );

  socket.on("disconnect", (reason) => {
    console.log(`disconnected: userId=${socket.data.userId} reason=${reason}`);
  });
});

httpServer.listen(4000, () => console.log("listening on :4000"));
```

### 3. Create a token issuer for testing — `mint-token.js`

```js
import jwt from "jsonwebtoken";

const JWT_SECRET = "replace-with-env-var-in-production";

// Good token: expires in 10 seconds (to test expiry without waiting long)
const shortToken = jwt.sign(
  { sub: "user-123", role: "user" },
  JWT_SECRET,
  { expiresIn: "10s" }
);

// Admin token: expires in 1 hour
const adminToken = jwt.sign(
  { sub: "admin-456", role: "admin" },
  JWT_SECRET,
  { expiresIn: "1h" }
);

// Bad token
const badToken = "this.is.not.valid";

console.log("SHORT TOKEN (expires 10s):", shortToken);
console.log("ADMIN TOKEN (expires 1h):", adminToken);
console.log("BAD TOKEN:", badToken);
```

```bash
node mint-token.js
```

### 4. Create a test client — `client.js`

```js
import { io } from "socket.io-client";

// Replace TOKEN with output from mint-token.js
const TOKEN = process.argv[2];

if (!TOKEN) {
  console.error("usage: node client.js <token>");
  process.exit(1);
}

const socket = io("http://localhost:4000", {
  auth: { token: TOKEN },
});

socket.on("connect", () => {
  console.log("connected as socket", socket.id);

  // Try a normal event — should work for any authenticated user
  socket.emit("message:send", { room: "general", content: "hello" }, (res) => {
    console.log("message:send ack:", res);
  });

  // Try an admin-only event — will be rejected for non-admins
  socket.emit("message:delete", "msg-789", (res) => {
    console.log("message:delete ack:", res);
  });
});

socket.on("connect_error", (err) => {
  console.error("connect_error:", err.message);
  // If err.message === "invalid token" or "no token", update and retry:
  // socket.auth.token = fetchNewToken();
  // socket.connect();
});

socket.on("token:expired", () => {
  console.log("server warned: token is about to expire / has expired");
});

socket.on("disconnect", (reason) => {
  console.log("disconnected:", reason);
});
```

```bash
npm install socket.io-client   # client-side package
```

### 5. Run the demo

Open three terminals:

```bash
# Terminal 1: start server
node server.js

# Terminal 2: connect with bad token — should get connect_error
node client.js this.is.not.valid

# Terminal 3: connect with short user token — watch it expire after 10s
node client.js <SHORT_TOKEN>

# Terminal 4 (optional): connect with admin token — message:delete should succeed
node client.js <ADMIN_TOKEN>
```

Expected observations:
- Bad token → `connect_error: invalid token` (never reaches `connection` handler)
- Short token → connects, succeeds on `message:send`, fails on `message:delete` (not admin), disconnects after ~10 seconds with `token:expired` warning first
- Admin token → connects, both events succeed, stays connected

---

## Produce the Artifact

Here is the security checklist / decision template for a Socket.IO authentication design. Fill this in for your system before shipping.

```
SOCKET.IO AUTH DESIGN CHECKLIST
================================

1. CREDENTIALS AT CONNECT
   [ ] Credentials are passed via socket.handshake.auth (NOT query params — 
       query params appear in server logs and load-balancer access logs)
   [ ] Middleware calls next(new Error(...)) on ANY failure — never silently skips
   [ ] Error message is generic to the client (no token internals leaked)
   [ ] Verified identity is written to socket.data, not trusted from client messages

2. NAMESPACE ISOLATION
   [ ] Sensitive namespaces (e.g., /admin) have their own io.of("/admin").use(...)
   [ ] The root namespace middleware does NOT grant access to child namespaces
   [ ] Namespace middleware runs in addition to, not instead of, global middleware

3. PER-EVENT AUTHORIZATION
   [ ] Authorization checks use socket.data (set at connect), not client-supplied fields
   [ ] Admin/privileged events use a role-check wrapper or explicit guard
   [ ] Errors returned via ack callback (not bare emit) for request-style events

4. CORS
   [ ] origin is an explicit allowlist, never "*" when credentials: true
   [ ] CORS is understood as a browser-only control; server-side clients bypass it
   [ ] allowedHeaders lists any custom auth headers if used

5. TOKEN EXPIRY STRATEGY
   [ ] Token lifetime: _____ minutes/hours
   [ ] Strategy chosen: [ ] A (server timer + disconnect)
                         [ ] B (client auth callback, reconnects with fresh token)
                         [ ] C (in-band token:refresh event)
   [ ] For Strategy A: clearTimeout on disconnect (no leak)
   [ ] For Strategy B: client auth function pulls token from live storage
   [ ] For Strategy C: refresh window is > 0 (warn before expiry, not after)

6. FAILURE MODES REVIEWED
   [ ] What happens if the token store (Redis, DB) is unavailable during middleware?
   [ ] What happens if the client sends no auth at all?
   [ ] What happens if a client spoofs another user's userId in a room-join event?
   [ ] What happens if the client manipulates socket.handshake fields after connect?
       (Answer: it cannot — handshake is frozen after middleware runs)
```

---

## Pitfalls

**Pitfall 1: Putting the token in the query string.**

```js
// WRONG
const socket = io("http://localhost:4000?token=eyJ...");
```

Query parameters appear in URLs, which appear in server access logs, load-balancer logs, browser history, and `Referer` headers. A token in a query string is a credential waiting to leak. Always use `auth: { token: "..." }` — the auth payload is sent in the request body of the handshake, not the URL.

**Pitfall 2: Trusting client-supplied room or identity data.**

```js
// WRONG: client tells server who they are
socket.on("join:room", (userId, roomId) => {
  rooms.addMember(roomId, userId);   // userId came from the client!
});

// RIGHT: server knows who the client is from verified handshake
socket.on("join:room", (roomId) => {
  rooms.addMember(roomId, socket.data.userId);   // set in middleware
});
```

If a client can supply an arbitrary `userId` that the server uses for authorization decisions, any client can impersonate any user. The user identity must come from `socket.data`, which only server-side middleware can write.

**Pitfall 3: `origin: "*"` with `credentials: true`.**

This is a hard browser error. The two options are mutually exclusive per the CORS spec. Either enumerate your allowed origins explicitly, or drop credentials (cookies) and rely solely on the auth payload.

**Pitfall 4: Not clearing the expiry timer on disconnect.**

```js
// WRONG — timer fires on an already-closed socket
const timer = setTimeout(() => socket.disconnect(true), msUntilExpiry);

// RIGHT — clean it up
const timer = setTimeout(() => socket.disconnect(true), msUntilExpiry);
socket.on("disconnect", () => clearTimeout(timer));
```

Without the cleanup, if the client disconnects naturally before the token expires, the server holds a live timer referencing a dead socket. This is a memory leak proportional to your connected-user count.

**Pitfall 5: Assuming middleware runs on every packet.**

`io.use()` middleware runs *once* — at connection time. It does not re-run for subsequent events or messages. If you revoke a user's token in your auth system (e.g., force-logout), the existing Socket.IO connection does not automatically become invalid. You must actively track live sockets by userId and call `socket.disconnect()` on revocation, or use Strategy A (timer) with a short enough window.

**Pitfall 6: Not handling `connect_error` on the client.**

If middleware rejects the connection, the client receives a `connect_error` event. Without a handler, Socket.IO's default reconnection logic will keep retrying with the same bad token indefinitely, hammering your server. Always handle `connect_error`:

```js
socket.on("connect_error", (err) => {
  if (err.message === "invalid token") {
    socket.disconnect();          // stop reconnection loop
    redirectToLogin();
  }
});
```

**Pitfall 7: Leaking authorization across rooms.**

Rooms in Socket.IO are in-memory sets of socket IDs — the server can put any socket in any room. If you allow clients to self-join rooms without authorization checks, a user can join a room they should not be in:

```js
// WRONG: client-driven room join with no check
socket.on("join", (room) => socket.join(room));

// RIGHT: server verifies access before joining
socket.on("join", async (room) => {
  const allowed = await canAccess(socket.data.userId, room);
  if (!allowed) return socket.emit("error:forbidden");
  socket.join(room);
});
```

Remember from L03: rooms are per-node state, but the authorization check must happen wherever the join request lands — this intersects with the scaling concern in L08.

**Pitfall 8: Using `next()` after calling `next(err)`.**

`next` must be called exactly once. Calling it twice (e.g., calling `next(err)` and then accidentally calling `next()` in a finally block) produces undefined behavior. Use early returns:

```js
io.use((socket, next) => {
  if (!socket.handshake.auth.token) {
    return next(new Error("no token"));   // return prevents fall-through
  }
  // ...
  next();
});
```

---

## Terms Used

- **Handshake** — The initial HTTP request(s) that establish a Socket.IO session. Contains headers, query parameters, and the `auth` payload. Frozen after middleware runs.
- **`socket.handshake.auth`** — The client-supplied credential object, sent in the body of the handshake request. Must be verified server-side before being trusted.
- **`io.use(fn)`** — Registers a connection-time middleware function that runs for every incoming socket before the `connection` event fires. Can accept or reject the connection.
- **`io.of("/ns").use(fn)`** — Same as `io.use`, but scoped to a specific namespace.
- **`io.engine.use(fn)`** — Registers an Express-style middleware at the raw HTTP/Engine.IO layer, before Socket.IO processing. Used for passport or session middleware that needs the full `req` object.
- **`socket.data`** — A per-socket plain object for storing verified state (user ID, role, etc.) written by server-side middleware. Inaccessible to clients.
- **`next(err)`** — Calling `next` with an `Error` argument in middleware rejects the connection. The error's `message` is sent to the client as the `connect_error` event's message.
- **`connect_error`** — Client-side event fired when middleware rejects the connection or the connection attempt fails.
- **CORS** — Cross-Origin Resource Sharing. Browser-enforced policy that controls which origins can make requests (including WebSocket upgrades) to the server. Bypassed by non-browser clients.
- **`credentials: true`** — CORS option that allows cookies and `Authorization` headers to be included in cross-origin requests. Requires `origin` to be an explicit allowlist (not `*`).
- **Token expiry** — The `exp` claim in a JWT that indicates when the token is no longer valid. Socket.IO middleware only runs at connect time, so expiry during a live connection requires an explicit strategy.
- **Strategy A / B / C** — The three main patterns for handling token expiry on long-lived connections: server-timer disconnect, client auth callback on reconnect, and in-band refresh event.
- **Per-event authorization** — Application-level checks inside event handlers (or wrapper functions) that verify a connected user has permission to perform a specific action, using identity stored in `socket.data`.

---

## Going Deeper

**Read next:**
- [Socket.IO Middlewares official docs](https://socket.io/docs/v4/middlewares/) — the canonical reference for `io.use`, error objects, and compatibility with Express middleware.
- [Socket.IO How To: Use with JWT](https://socket.io/how-to/use-with-jwt) — the official guide covering both `io.use` and `io.engine.use` patterns with code examples.
- [Socket.IO Client Options — auth](https://socket.io/docs/v4/client-options/#auth) — covers the function form of the auth option for dynamic token supply on reconnect.
- OWASP WebSocket Security Cheat Sheet — covers transport-level threats (the things auth middleware cannot fix).

**Practice:**
1. Extend the demo to support token revocation: maintain a server-side `Set<string>` of revoked JTIs, and check it in middleware.
2. Add a `/admin` namespace with its own stricter middleware and verify that a non-admin token can connect to `/` but not `/admin`.
3. Implement Strategy C (in-band refresh): the server emits `token:expiring` 60 seconds before expiry, the client fetches a new token and emits `token:refresh`, and the server re-verifies without disconnecting.

**Bridge to L07 — Reconnection, Backoff, and State Recovery:**
You have now built a connection that cannot be entered without valid credentials and cannot be silently held after those credentials expire. The next question is what happens to the legitimate user when the network drops and their client reconnects — not just whether they re-authenticate, but whether they lose messages, duplicate events, or encounter race conditions between the old socket draining and the new one starting. That is the reconnection problem, and it is deeper than it looks.
