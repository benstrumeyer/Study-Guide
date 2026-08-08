# Authentication, Proxies, and the Intermediary Gauntlet

> **The messy middle**: Real WebSocket connections don't travel a clean wire — they fight through a gauntlet of proxies, gateways, and load balancers, each with opinions about idle connections, headers, and when to hang up.

**Tier:** Advanced  ·  **Lesson handle:** Stand up a WebSocket service behind a reverse proxy, prove the Upgrade passes end to end, then tune heartbeat interval below the proxy's idle timeout so connections survive — and document the exact knobs touched.

---

## Intuition

Imagine you are trying to have a phone conversation through a corporate switchboard operator. The operator doesn't understand that you want to hold the line open indefinitely — their job is to connect calls and move on. Every sixty seconds of silence, they assume the call is over and disconnect you. You also can't whisper your badge number to the operator (there's no mechanism for that); you have to arrange credentials before you even pick up the receiver.

That is the WebSocket authentication and proxy problem in one image. The "operator" is any intermediary in your network path: an nginx reverse proxy, an AWS Application Load Balancer, Cloudflare, an API gateway. Each one was designed primarily for HTTP request/response traffic. WebSocket connections are long-lived, stateful, and bursty — everything those intermediaries weren't designed to handle natively. You have to explicitly teach each layer to pass the upgrade, hold the line, and step out of the way.

The authentication problem is equally awkward. You cannot send an `Authorization: Bearer <token>` header from a browser WebSocket because the browser API simply doesn't expose that lever. You have to work around the API's limitations — and the workarounds each come with their own security surface area.

This lesson walks you through both halves: getting credentials onto the wire in a way that doesn't leak them, and getting the Upgrade through every intermediary in your stack without silent timeouts killing your connections hours later.

---

## What's actually happening

### The browser API's deliberate omissions

The browser `WebSocket` constructor takes exactly two arguments:

```js
const ws = new WebSocket(url, protocols);
```

The `url` is the WebSocket endpoint. The `protocols` argument is an array (or single string) that populates the `Sec-WebSocket-Protocol` request header. That is the entire surface area. You cannot set `Authorization`, `Cookie` (beyond what the browser attaches automatically), or any other custom header. This is not an oversight — it was a deliberate choice to keep the API minimal. The consequence is that you must smuggle authentication credentials through one of the three mechanisms the API does expose.

### Authentication mechanism 1: Cookies

Browsers automatically attach all cookies scoped to the origin when the WebSocket upgrade request goes out. If you use `HttpOnly; Secure; SameSite=Strict` session cookies — the same ones that authenticate your REST API — WebSocket connections get them for free.

The catch: WebSockets are not subject to the Same-Origin Policy in the same way HTTP requests are. A malicious page on a different origin can open a WebSocket to your server, and the user's cookies will travel with it. This is the Cross-Site WebSocket Hijacking (CSWSH) attack, a WebSocket analogue to CSRF. The defense is to check the `Origin` header on the server during the handshake and reject any origin you do not recognize. Some frameworks (Django Channels, Spring WebSocket) do this by default; others do not.

Cookies also carry a usability constraint: if you are building an API consumed by non-browser clients (mobile apps, CLI tools, other services), cookie-based auth forces awkward session management on those clients.

### Authentication mechanism 2: Token in the query string

```js
const ws = new WebSocket(`wss://api.example.com/ws?token=${accessToken}`);
```

The server reads `req.url`, extracts the token from the query string, validates it, and rejects the handshake with HTTP 401 if it fails.

The attraction is simplicity — it works from any client and requires no browser API tricks. The problem is that query strings end up in access logs everywhere: your nginx `access.log`, your application server, your ALB access logs, your CDN edge logs. A JWT with a two-hour lifetime sitting in a log file is an attractive target. For short-lived tokens (seconds rather than minutes) issued specifically for the handshake — sometimes called "tickets" — this approach is acceptable. The server generates a one-time-use ticket, the client exchanges it immediately, and even if it leaks into a log it expires too fast to exploit.

### Authentication mechanism 3: Subprotocol header smuggling

```js
const ws = new WebSocket(url, [`bearer.${accessToken}`]);
```

The server sees this in the `Sec-WebSocket-Protocol` request header. It extracts and validates the token, then echoes back an acceptable subprotocol in the handshake response. Some implementations respond with a fixed string like `"authenticated"`:

```
HTTP/1.1 101 Switching Protocols
Sec-WebSocket-Protocol: authenticated
```

This is technically a misuse of the subprotocol field — it was designed to negotiate application-level framing protocols, not to carry credentials. But it keeps the token out of the URL and out of logs. The token does appear in the HTTP Upgrade request, which means it will appear in proxy access logs that log request headers (most do not by default, but some security logging configurations do). Treat this as a moderate improvement over query strings rather than a fully secure solution.

### Authentication mechanism 4: First-message authentication

Establish the WebSocket connection unauthenticated (or with a cookie that grants "connected but not authorized"), then require the client to send an auth message as the first frame before any business messages are processed:

```js
// Client
ws.onopen = () => {
  ws.send(JSON.stringify({ type: "auth", token: accessToken }));
};

// Server
ws.on("message", (raw) => {
  if (!session.authenticated) {
    const msg = JSON.parse(raw);
    if (msg.type === "auth" && validate(msg.token)) {
      session.authenticated = true;
      ws.send(JSON.stringify({ type: "auth_ok" }));
    } else {
      ws.close(4001, "Unauthorized");
    }
    return;
  }
  // handle normal messages
});
```

This is clean — the token never touches the URL or the handshake headers — but it opens a brief window between connection establishment and authentication where the TCP socket exists but the session is unauthorized. If your server allocates significant resources on connection establishment (before the auth message arrives), you have a resource exhaustion vector. The defense is to set a short authentication deadline (e.g., close unauthenticated connections after 5 seconds) and to not allocate expensive resources until auth succeeds.

### Token expiry over long-lived connections

A JWT with a 15-minute expiry sounds short, but a WebSocket connection can live for hours or days. Once the handshake completes, the server validated the token and created the session. Nothing automatically re-validates the token on every message. By default, a client connected at 09:00 with a token expiring at 09:15 still has a live socket at 10:00.

This may be intentional — you validated identity at connection time, and that's enough. But if you need continuous authorization (for example, a user's permissions changed, or they were revoked mid-session), you need an in-band refresh mechanism.

The most practical pattern is:

1. Client tracks when its access token will expire.
2. Before expiry (at roughly 80–90% of the lifetime), client sends a refresh message over the live WebSocket:
   ```json
   { "type": "token_refresh", "token": "<new_access_token>" }
   ```
3. Server validates the new token, updates the session, and sends an acknowledgment:
   ```json
   { "type": "token_refresh_ok", "expires_at": 1719000000 }
   ```
4. If the client fails to refresh in time, the server sends a warning, then closes with code 4003 ("session expired") to signal the client to reauthenticate by reconnecting.

The refresh token itself (the credential used to obtain new access tokens) should never travel over the WebSocket. That flow belongs to your auth server (OIDC, OAuth 2.0) and happens over HTTPS. The WebSocket only sees access tokens.

### The Upgrade header gauntlet

The HTTP Upgrade mechanism works like this: the client sends a regular HTTP/1.1 request with `Upgrade: websocket` and `Connection: Upgrade`. If the server agrees, it responds `101 Switching Protocols` and the connection is promoted.

Proxies that don't understand this mechanism will strip the `Upgrade` header (it's a hop-by-hop header, meaning each proxy is supposed to consume it rather than forward it). Most older or misconfigured proxies do exactly that — they silently swallow the upgrade request and forward a regular HTTP GET to the backend. The backend responds with something unexpected; the proxy returns a confused HTTP response to the client; the client gets an error. Nothing in the error tells you "the proxy ate your Upgrade header."

```mermaid
sequenceDiagram
    participant Browser
    participant Proxy
    participant Server
    Browser->>Proxy: GET /ws?token=ticket-abc<br/>Upgrade: websocket
    Proxy->>Server: forward with Upgrade + Connection headers
    Server->>Server: validate token, check Origin header
    Server-->>Proxy: 101 Switching Protocols
    Proxy-->>Browser: 101 Switching Protocols
    Note over Browser,Server: connection now WebSocket-framed
    Browser->>Server: token_refresh message near expiry
    Server-->>Browser: token_refresh_ok
```
*The proxy only needs to forward two headers correctly — everything after the 101 is opaque to it.*

Every proxy in your chain must be explicitly told to forward the Upgrade. In nginx, the canonical configuration is:

```nginx
location /ws/ {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

Three things are critical here:

- `proxy_http_version 1.1`: nginx defaults to HTTP/1.0 for upstream connections. HTTP/1.0 does not support the Upgrade mechanism at all. This directive is the single most commonly missing line in broken WebSocket configs.
- `proxy_set_header Upgrade $http_upgrade`: forwards the Upgrade header the client sent.
- `proxy_set_header Connection "upgrade"`: sets the Connection header to `upgrade` explicitly. Using `$connection_upgrade` (a variable sometimes referenced in older docs) requires the `map` block below; the literal string `"upgrade"` is simpler for most cases.

Some guides define a `map` block to also handle non-WebSocket requests on the same upstream:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}
```

This tells nginx to set `Connection: upgrade` when there is an Upgrade header, and `Connection: close` otherwise. It is cleaner if the same upstream serves both HTTP and WebSocket traffic.

### Idle timeouts: the hidden guillotine

Every intermediary has an idle timeout — the duration of silence after which it assumes the connection is dead and closes the TCP socket. "Silence" typically means no bytes in either direction; ping/pong frames do count as traffic for most (but not all) intermediaries.

The problem is that WebSocket connections are routinely idle for real: a chat app has no traffic between 2 AM and 7 AM. The proxy cuts the connection. The client doesn't find out until it tries to send a message and gets a broken pipe error. If reconnection logic isn't solid (covered in rung 9), users see mysterious disconnects.

The landscape, in approximate terms (verify exact current values in each product's docs — these change):

**nginx** defaults `proxy_read_timeout` to 60 seconds. For WebSocket upstreams, raise it to at least 10 minutes, or whatever your heartbeat interval is plus a generous margin:

```nginx
location /ws/ {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;    # 1 hour — tune to your heartbeat + margin
    proxy_send_timeout 3600s;
}
```

**AWS Application Load Balancer** has a configurable idle timeout. The default (at time of writing) is 60 seconds, and it can be raised to 4000 seconds. For WebSocket connections, AWS recommends setting this higher than your heartbeat interval. Check the current AWS docs for the exact configurable range.

**AWS API Gateway (WebSocket API)** imposes a hard maximum connection duration of 2 hours — no configuration can extend this. It also disconnects idle connections after 10 minutes of inactivity (no messages in either direction). These are hard limits of the managed service, not tunable parameters. If you need connections longer than 2 hours, API Gateway WebSocket is the wrong tool; use a direct ALB-to-EC2 or container path.

**Cloudflare** (proxied traffic) imposes an idle timeout on WebSocket connections for free and pro plans. Enterprise plans can negotiate extended timeouts. Check the current Cloudflare connection limits documentation for exact figures — these numbers have changed over the years and will continue to. The practical guidance: if you are behind Cloudflare, your heartbeat interval must be well below whatever the current idle limit is.

**Google Cloud Load Balancing** and **Azure Application Gateway** have their own timeout settings. The principle is always the same: find the "backend service timeout" or "session timeout" setting, set it above your heartbeat interval.

The rule of thumb: set your heartbeat (ping) interval to no more than half the most restrictive idle timeout in your entire proxy chain. If nginx is configured for 300 seconds but you're also behind an ALB with a 60-second timeout, you're running at 60-second effective timeout. The most restrictive intermediary wins.

### Connection buffering during deploys

When you deploy a new version of your backend and the old instances shut down, what happens to WebSocket connections that are mid-flight? This is the connection draining problem.

Most reverse proxies and load balancers support connection draining (sometimes called "deregistration delay"): when an instance is marked for removal, the LB stops sending it new connections but gives existing connections a grace period to finish. For HTTP requests that grace period is measured in seconds. For WebSocket connections, "finishing" can mean hours.

If your drain timeout is shorter than the longest-lived WebSocket connection on that instance, the LB will forcibly close those connections when the drain timer expires. The client sees a 1006 abnormal closure, which — from its perspective — looks like a server crash. If your reconnection logic (rung 9) is working, this is survivable. But it means your deploy strategy needs to account for WebSocket connection lifetime.

Practical options:

1. **Drain and wait with a cap**: set the drain timeout to something reasonable (say, 5 minutes) and accept that long-lived connections will see an abnormal close. Clients reconnect to the new instance.
2. **Graceful close signal**: before the instance shuts down, have it send close frames (`1001 Going Away`) to all connected clients. The `1001` code tells the client "server is shutting down — please reconnect." This is the cleanest user experience.
3. **Scheduled maintenance windows**: if connections truly cannot be interrupted, schedule deploys during low-traffic windows and maximize the drain timeout.

In Kubernetes, this typically means handling `SIGTERM` in your application: catch the signal, iterate over all open connections, send `1001 Going Away`, wait for client close confirmations or a deadline, then exit. The `preStop` hook and `terminationGracePeriodSeconds` give you the time window.

---

## The workflow (copy this)

This procedure demonstrates the full gauntlet: a WebSocket server behind nginx, with authentication and tuned timeouts.

### Step 0: Prerequisites

You need Node.js, nginx, and a terminal. The proof runs locally; adapt to your actual infrastructure.

### Step 1: Write the server

```js
// server.js
import { WebSocketServer, WebSocket } from "ws";
import http from "http";
import url from "url";

const VALID_TOKENS = new Set(["secret-token-abc"]);

const server = http.createServer((req, res) => {
  res.writeHead(404);
  res.end();
});

const wss = new WebSocketServer({ noServer: true });

server.on("upgrade", (req, socket, head) => {
  const parsed = url.parse(req.url, true);

  // --- Authentication ---
  // Option A: token in query string (short-lived ticket pattern)
  const token = parsed.query.token;
  if (!token || !VALID_TOKENS.has(token)) {
    socket.write("HTTP/1.1 401 Unauthorized\r\n\r\n");
    socket.destroy();
    return;
  }

  // Option B (add-on): check Origin header to prevent CSWSH
  const origin = req.headers["origin"];
  const allowedOrigins = new Set(["http://localhost:3000", "https://app.example.com"]);
  if (origin && !allowedOrigins.has(origin)) {
    socket.write("HTTP/1.1 403 Forbidden\r\n\r\n");
    socket.destroy();
    return;
  }

  wss.handleUpgrade(req, socket, head, (ws) => {
    wss.emit("connection", ws, req);
  });
});

wss.on("connection", (ws, req) => {
  console.log("Client connected");

  // Server-side heartbeat: track last pong time
  ws.isAlive = true;
  ws.on("pong", () => { ws.isAlive = true; });

  ws.on("message", (data) => {
    const msg = JSON.parse(data);

    if (msg.type === "token_refresh") {
      // In a real app: validate msg.token against your auth server
      console.log("Token refreshed for session");
      ws.send(JSON.stringify({ type: "token_refresh_ok" }));
      return;
    }

    // Echo back for demo
    ws.send(JSON.stringify({ type: "echo", payload: msg }));
  });

  ws.on("close", (code, reason) => {
    console.log(`Closed: ${code} ${reason}`);
  });
});

// Server-side heartbeat interval (must be shorter than proxy idle timeout)
const HEARTBEAT_INTERVAL_MS = 30_000; // 30 seconds
const heartbeat = setInterval(() => {
  wss.clients.forEach((ws) => {
    if (ws.isAlive === false) {
      console.log("Dead peer detected, terminating");
      ws.terminate();
      return;
    }
    ws.isAlive = false;
    ws.ping();
  });
}, HEARTBEAT_INTERVAL_MS);

wss.on("close", () => clearInterval(heartbeat));

// Graceful shutdown on SIGTERM (for deploy draining)
process.on("SIGTERM", () => {
  console.log("SIGTERM received — draining connections");
  wss.clients.forEach((ws) => {
    ws.close(1001, "Server shutting down");
  });
  setTimeout(() => {
    server.close(() => process.exit(0));
  }, 5000); // 5-second grace period for clients to acknowledge close
});

server.listen(8080, () => console.log("WebSocket server on :8080"));
```

### Step 2: Write the nginx config

```nginx
# /etc/nginx/sites-available/websocket-demo
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name localhost;

    location /ws/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;                        # REQUIRED for Upgrade
        proxy_set_header Upgrade $http_upgrade;        # forward Upgrade header
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # Tune these above your heartbeat interval
        proxy_read_timeout  120s;   # 2x the 30s heartbeat interval
        proxy_send_timeout  120s;
    }
}
```

Enable the config:

```bash
sudo ln -s /etc/nginx/sites-available/websocket-demo /etc/nginx/sites-enabled/
sudo nginx -t
sudo nginx -s reload
```

### Step 3: Prove the Upgrade passes end to end

Use `curl` to inspect the raw handshake:

```bash
curl -v \
  --include \
  --no-buffer \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  -H "Sec-WebSocket-Version: 13" \
  "http://localhost/ws/?token=secret-token-abc"
```

In the output you are looking for:

```
< HTTP/1.1 101 Switching Protocols
< Upgrade: websocket
< Connection: upgrade
< Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

If you instead see `HTTP/1.1 400 Bad Request` or `HTTP/1.1 502 Bad Gateway`, the Upgrade is not passing through. Check that `proxy_http_version 1.1` is present.

To test with a real WebSocket client:

```bash
# Install wscat if needed: npm install -g wscat
wscat -c "ws://localhost/ws/?token=secret-token-abc"
```

You should connect successfully. Try a bad token:

```bash
wscat -c "ws://localhost/ws/?token=wrong-token"
# Expected: error: Unexpected server response: 401
```

### Step 4: Verify heartbeat keeps the connection alive

Open the connection, then wait longer than the `proxy_read_timeout` without sending any application messages. The server's heartbeat pings will fire every 30 seconds; nginx's timeout is 120 seconds. The connection should stay open.

To observe this, add logging to the heartbeat:

```js
ws.on("ping", () => console.log("ping received from server"));
ws.on("pong", () => console.log("pong received from client"));
```

Or watch nginx's access log — you will not see heartbeat frames there (they're handled below the HTTP layer), which is the point: the proxy sees traffic, doesn't time out, but the log doesn't fill with noise.

### Step 5: Test graceful shutdown

Send SIGTERM to the server process:

```bash
kill -TERM <server-pid>
```

Watch the wscat session: you should see the connection close with code 1001 and reason "Server shutting down", not an abrupt disconnect.

### Step 6: Document the knobs

Create a `proxy-knobs.md` file (or equivalent runbook section) that records:

| Layer | Setting | Value | Why |
|---|---|---|---|
| nginx | `proxy_http_version` | `1.1` | Required for Upgrade |
| nginx | `proxy_set_header Upgrade` | `$http_upgrade` | Forward Upgrade header |
| nginx | `proxy_set_header Connection` | `$connection_upgrade` | Forward Connection header |
| nginx | `proxy_read_timeout` | `120s` | 2x heartbeat interval (30s) |
| nginx | `proxy_send_timeout` | `120s` | Symmetric |
| App server | Heartbeat interval | `30s` | Below nginx read timeout |
| App server | SIGTERM drain | `5s` | Grace period for client acks |
| Auth | Token location | Query string (ticket) | Short-lived; acceptable log risk |
| Auth | Token expiry | 60 minutes | Refresh at 80% (48 min) |

This is your proof artifact for rung 8.

---

## Produce the artifact

Fill in this decision template for your own deployment. It captures every knob you must configure for a production WebSocket setup behind a proxy.

```markdown
# WebSocket Proxy Configuration Record
Project: _______________
Date: _______________

## Authentication mechanism
- [ ] Cookie (HttpOnly; Secure; SameSite=Strict)
  - CSWSH mitigation: Origin header checked? ___
- [ ] Short-lived ticket in query string
  - Ticket TTL: ___ seconds
  - One-time use enforced? ___
- [ ] Subprotocol header smuggling
  - Confirmed headers are not logged by proxy? ___
- [ ] First-message auth
  - Unauthenticated connection timeout: ___ seconds
  - Resource allocation deferred until auth? ___

## Token refresh
- Access token lifetime: ___ minutes
- Refresh triggered at: ___% of lifetime
- Refresh mechanism: [ ] in-band message  [ ] reconnect with new token
- Close code on server-enforced expiry: ___

## Proxy chain (list all intermediaries, outermost first)
1. _______________ (e.g., Cloudflare CDN)
   - WebSocket support confirmed: ___
   - Idle timeout: ___ seconds  (source: ___ docs, date checked: ___)
   - Any hard limits (max duration, etc.): ___
2. _______________ (e.g., AWS ALB)
   - Idle timeout configured: ___ seconds
   - Connection draining / deregistration delay: ___ seconds
3. _______________ (e.g., nginx)
   - proxy_http_version: ___
   - Upgrade header forwarded: ___
   - proxy_read_timeout: ___ seconds
   - proxy_send_timeout: ___ seconds

## Heartbeat
- Heartbeat interval: ___ seconds
- Set to less than most restrictive idle timeout above? ___
- Server terminates on missed pongs after: ___ consecutive misses

## Deploy / drain
- SIGTERM handler implemented? ___
- Close code sent on shutdown: ___
- Drain grace period: ___ seconds
- LB deregistration delay: ___ seconds (must be >= drain grace period)

## Origin / CSRF
- Origin header validated on upgrade? ___
- Allowed origins list: ___
```

---

## Pitfalls

### Pitfall 1: Missing `proxy_http_version 1.1`

**Symptom**: Clients get 502 Bad Gateway or connection immediately closes after upgrade attempt. nginx's error log shows upstream returning unexpected HTTP version.

**Fix**: Add `proxy_http_version 1.1;` to the `location` block. nginx defaults to HTTP/1.0 for upstream connections, and HTTP/1.0 has no Upgrade mechanism.

---

### Pitfall 2: Setting `Connection: Upgrade` literally without the map block

**Symptom**: Works for WebSocket connections but breaks regular HTTP keep-alive connections on the same upstream.

**Fix**: Use the `map` block so that `Connection` is set to `upgrade` only when there is an `Upgrade` header, and to `close` otherwise. Or keep WebSocket and HTTP traffic on separate location blocks.

---

### Pitfall 3: Tuning nginx timeout but ignoring a stricter intermediary

**Symptom**: Connections drop at a suspiciously round interval (e.g., exactly 60 seconds) even after you raised `proxy_read_timeout` to 600.

**Fix**: You have a second proxy in the chain with its own timeout. Common culprits: an ALB sitting in front of nginx, a Cloudflare proxy, or a corporate firewall. Identify every intermediary and check each one's idle timeout. The most restrictive one governs.

---

### Pitfall 4: Token in query string without the ticket pattern

**Symptom**: Long-lived JWTs appear in nginx access logs, ALB access logs, and potentially CDN logs. A log breach leaks valid credentials.

**Fix**: Either use the ticket pattern (server-generated one-time token, expires in seconds, issued over HTTPS immediately before the WebSocket connect) or move to cookie-based auth with CSWSH mitigation.

---

### Pitfall 5: No Origin header check with cookie auth

**Symptom**: Any web page can open a WebSocket to your server and the user's session cookie comes along. Cross-site WebSocket hijacking allows a malicious site to make authenticated WebSocket calls on the user's behalf.

**Fix**: On the server, during the upgrade handler, read `req.headers.origin`. Reject (with HTTP 403) any origin not in your allowlist. Do this before calling `handleUpgrade`.

---

### Pitfall 6: Long-lived token without an in-band refresh

**Symptom**: Connections established early in the day start failing with permission errors (or returning stale data) hours later because the access token the server cached has expired or the user's permissions changed.

**Fix**: Implement in-band token refresh (as described above). If you use JWT, check `exp` on each message handler call and return a structured error if the session token is stale; require re-auth via a new connection or a refresh message.

---

### Pitfall 7: No SIGTERM handler — connections die abruptly on deploy

**Symptom**: Every deploy produces a wave of 1006 "Abnormal Closure" errors in client logs. Users see disconnects coinciding with deployments.

**Fix**: Catch `SIGTERM`, send `1001 Going Away` to all connected clients, wait for acknowledgment or a short deadline, then exit. The `1001` code tells compliant clients to reconnect — which they can do, because the new instance is already running.

---

### Pitfall 8: Allocating resources before authentication completes

**Symptom**: An attacker opens thousands of unauthenticated WebSocket connections. Each one allocates memory, spawns a goroutine or event loop entry, reserves a file descriptor. Server OOMs before any of them send an auth message.

**Fix**: Do not allocate session-level resources until authentication succeeds. For first-message auth, set a deadline (e.g., `setTimeout(() => ws.close(4001, "Auth timeout"), 5000)`) so unauthenticated sockets self-destruct. This is the WebSocket equivalent of TCP SYN flood mitigation.

---

## Terms used

- **CSWSH (Cross-Site WebSocket Hijacking)**: An attack where a malicious page on a different origin opens a WebSocket to your server, piggy-backing on the victim's cookies. Mitigated by checking the `Origin` header on upgrade.

- **`Sec-WebSocket-Protocol`**: The HTTP header used to negotiate an application-level subprotocol (e.g., `graphql-ws`, `v1.chat`). Sometimes misused to smuggle authentication tokens.

- **`Sec-WebSocket-Key` / `Sec-WebSocket-Accept`**: The challenge/response pair in the HTTP Upgrade handshake. The server computes `Accept` by hashing `Key` with a fixed GUID. This proves the server understands WebSocket — it is not an authentication mechanism.

- **Idle timeout**: The duration after which a proxy or load balancer closes a connection that has transmitted no bytes. Distinct from an application-level session timeout.

- **`proxy_read_timeout`**: The nginx directive controlling how long nginx waits for data from the upstream before declaring the connection dead and closing it. Must be set above the heartbeat interval for WebSocket upstreams.

- **`proxy_http_version 1.1`**: nginx directive that sets the HTTP version used for upstream connections. Required for WebSocket proxying because HTTP/1.0 has no Upgrade mechanism.

- **Ticket / one-time token**: A short-lived, single-use token generated server-side for the sole purpose of authenticating a WebSocket upgrade. Limits the impact of token leakage into logs.

- **In-band refresh**: Sending a new credential over an already-open WebSocket connection to extend the session without reconnecting.

- **Connection draining**: A load balancer behavior where a backend being removed stops receiving new connections but is allowed time to finish (drain) existing ones.

- **`1001 Going Away`**: WebSocket close status code indicating the server is shutting down or the client is navigating away. Signals to the other side that this is a planned close, not a failure.

- **`proxy_set_header Upgrade`**: The nginx directive that forwards the `Upgrade` header from the client request to the upstream. Without it, the upstream never learns the client wants to upgrade.

- **Hop-by-hop header**: An HTTP header that is consumed by a single forwarding hop and not passed to the next. `Upgrade` and `Connection` are hop-by-hop, which is why proxies must be explicitly configured to forward them.

---

## Going deeper

**What to read:**

- The nginx documentation on proxying WebSocket connections — specifically the section on `proxy_http_version` and the `map`-based `$connection_upgrade` pattern.
- OWASP's guidance on Cross-Site WebSocket Hijacking, which covers Origin validation in depth.
- Your cloud provider's current documentation for ALB/NLB idle timeout configuration — AWS, GCP, Azure, and Cloudflare all publish these; the numbers change without notice, so bookmark the live docs rather than memorizing values.
- RFC 6455 Section 10 (Security Considerations) covers the Origin model and the reasons behind certain API limitations.
- The `ws` library documentation for Node.js — particularly the `noServer` mode, which gives you full control over the upgrade handshake for authentication.

**What to practice:**

1. Add TLS termination to the nginx config above (use a self-signed cert locally, or certbot for a real domain). Verify that the WebSocket connection still upgrades correctly over WSS.
2. Introduce a second proxy in front of nginx (e.g., HAProxy) and trace what breaks when the inner proxy's timeout is shorter than the outer one's.
3. Implement the in-band token refresh pattern end-to-end: have the server send a `token_expiring_soon` message, have the client respond with a fresh token, and confirm the session continues without reconnecting.

**Bridge to rung 9:**

Authentication and proxy survival assume a single-node setup. The next rung, Horizontal Scale: Fan-Out, Sticky Sessions, and Reconnection, introduces the problem that appears when you finally scale to multiple nodes — and discovers that authentication tokens, in-band state, and reconnection logic all need to be rethought when any request can land on any server.
