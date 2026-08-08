# Lifecycle, Signals, and PID 1
> **Graceful shutdown**: make a container drain in-flight work and exit cleanly when told to stop — instead of being killed mid-flight.

**Tier:** Expert  ·  **Lesson handle:** Make a container shut down gracefully: ensure the app is PID 1 (or run under an init), handle SIGTERM to drain and exit cleanly within the stop grace period, and demonstrate that an in-flight unit of work completes instead of being killed mid-flight.

---

## Intuition

Imagine you run a small diner. One afternoon you decide to close early. You flip the sign to "Closed" and lock the front door. A reasonable staff knows what that means: finish the plate that is already on the grill, hand it to the customer, clear the table, and then leave. They do not drop the plate on the floor and sprint out the back.

Now imagine your staff are wearing noise-canceling headphones and never saw you flip the sign. After thirty seconds of no response you cut the power. Every plate hits the floor.

That is the difference between a container with graceful shutdown and one without.

Docker's stop mechanism is the sign-flip: it sends SIGTERM to the process, waits a configurable grace period, and then sends SIGKILL if the process has not exited. The grace period is your window to finish the plate. Whether your app even *receives* the sign-flip depends entirely on two things: whether it is running as PID 1, and what form the Dockerfile's `CMD`/`ENTRYPOINT` instructions use.

Get both right and deploys, scale-downs, and rolling updates become graceful. Get either wrong and you are always cutting the power.

---

## What's actually happening

### The container lifecycle

A container moves through a defined set of states:

- **Created** — image layers are assembled, a writable layer is added, network and mount configuration is attached. No process is running yet.
- **Running** — the entrypoint process is alive. This is the only state where your application is doing work.
- **Paused** — the kernel cgroup freezer has suspended all processes; they are frozen in memory but not killed. Used by `docker pause` / `docker unpause`. Rare in practice.
- **Stopped (exited)** — the entrypoint process has terminated. The writable layer and metadata still exist on disk; you can inspect logs, copy files out, even restart it.
- **Removed** — `docker rm` cleans up the writable layer and metadata. Once here, the container is gone.

The transition you care most about is **Running → Stopped**. That is what `docker stop` triggers, and it is where graceful shutdown either happens or does not.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Running: docker start
    Running --> Paused: docker pause
    Paused --> Running: docker unpause
    Running --> Stopped: docker stop (SIGTERM, then SIGKILL)
    Stopped --> Running: docker start
    Stopped --> Removed: docker rm
    Removed --> [*]
```

*A container is in exactly one of these states at any moment; only Running is where your application does work.*

### What `docker stop` actually does

When you run `docker stop <container>` (or an orchestrator decides to terminate a container), Docker:

1. Sends **SIGTERM** to the process at PID 1 inside the container.
2. Waits up to the stop grace period (default 10 seconds; configurable with `--time` or the `STOPSIGNAL` + `--stop-timeout` Compose keys).
3. If the process has not exited by then, sends **SIGKILL**, which cannot be caught or ignored — the kernel terminates the process immediately.

SIGKILL is the floor-drop. Everything still in memory — database transactions, in-flight HTTP requests, partially written files — vanishes. Your job is to finish your work and call `exit(0)` before the SIGKILL lands.

### PID 1 and why it is special

Inside a Linux process namespace (which Docker uses for isolation), PID 1 has a unique status in the kernel:

- **Signal defaults are suppressed.** The kernel does *not* deliver default signal actions to PID 1 unless the process has explicitly installed a handler for that signal. This means if your app does not explicitly trap SIGTERM, and it happens to be PID 1, the signal is silently dropped. The app keeps running. Docker waits. SIGKILL lands.
- **Zombie reaping.** When any process in the namespace exits, it becomes a zombie until its parent calls `wait()`. Normally `init` (PID 1) reaps orphan zombies — processes whose parents exited before them. If your app is PID 1 and it never calls `wait()`, zombie processes accumulate, leaking PIDs and eventually breaking the namespace.

A typical Node.js server, Python web app, or Java service is not written to handle either of these PID 1 responsibilities. That is fine — you should not have to patch your app code. But you do have to ensure it either: (a) runs as PID 1 in exec form so signals arrive correctly and you have added a SIGTERM handler, or (b) runs under a lightweight init that handles both duties on its behalf.

### Exec form vs shell form: the signal delivery trap

This is the most common source of silent graceful-shutdown failures.

**Shell form:**
```dockerfile
CMD node server.js
```

Docker translates this to:
```
/bin/sh -c "node server.js"
```

Your container has two processes: PID 1 is `/bin/sh`, and your Node process is a child. When SIGTERM arrives, it goes to `/bin/sh`. The shell does not forward signals to its children. Node never sees SIGTERM. The grace period expires. SIGKILL kills the shell, which also kills Node — abruptly.

**Exec form:**
```dockerfile
CMD ["node", "server.js"]
```

Docker passes this array directly to `execve`. There is no shell wrapper. Your Node process *is* PID 1. SIGTERM arrives directly. If you have registered a SIGTERM handler, it fires. You drain and exit cleanly.

The exec-form array syntax (double-quoted JSON array, no shell interpolation) is the correct default for `CMD` and `ENTRYPOINT` in production images. Shell form has its place — variable substitution in `RUN` steps, for example — but never in the final `CMD`/`ENTRYPOINT` of a production image.

```mermaid
flowchart TD
    A["docker stop sends SIGTERM to PID 1"] --> B{"CMD/ENTRYPOINT form?"}
    B -->|"shell form: CMD node server.js"| C["PID 1 is /bin/sh"]
    C --> D["shell does not forward SIGTERM to the child"]
    D --> E["grace period expires - SIGKILL kills shell and child"]
    B -->|"exec form: CMD [node, server.js]"| F["PID 1 is the app process itself"]
    F --> G["app's SIGTERM handler fires"]
    G --> H["app drains in-flight work, exits cleanly"]
```

*Same signal, same grace period — the CMD form alone decides whether it ever reaches your code.*

### ENTRYPOINT + CMD together

A quick reminder of how the two instructions compose, because the interaction matters for signal delivery:

```dockerfile
ENTRYPOINT ["node"]
CMD ["server.js"]
```

These merge into `["node", "server.js"]`. PID 1 is `node`. Good.

```dockerfile
ENTRYPOINT ["/bin/sh", "-c"]
CMD ["node server.js"]
```

PID 1 is `/bin/sh`. Bad. Do not do this in production images.

The practical rule: if you need a startup wrapper script (setting env vars, running migrations before the server starts), write the script and `exec` into your app at the end. The `exec` syscall replaces the shell process with your app, making your app PID 1.

```bash
#!/bin/sh
set -e
echo "Running migrations..."
node migrate.js
exec node server.js      # <-- exec replaces the shell; node becomes PID 1
```

Without `exec` at the end, the shell stays as PID 1 and your app is a child that will never receive SIGTERM.

### Writing a SIGTERM handler

The application side of graceful shutdown is a SIGTERM handler that: stops accepting new work, finishes in-flight work, releases resources (database connections, file locks), and exits with an appropriate code.

**Node.js example:**

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  // Simulate a slow request (500ms of work)
  setTimeout(() => {
    res.writeHead(200);
    res.end('done\n');
  }, 500);
});

server.listen(3000, () => {
  console.log('Listening on :3000');
});

process.on('SIGTERM', () => {
  console.log('SIGTERM received — draining...');
  server.close(() => {
    // server.close() stops accepting new connections and calls this
    // callback only after all existing connections finish.
    console.log('All connections closed — exiting.');
    process.exit(0);
  });

  // Safety net: if drain takes too long, exit anyway before SIGKILL
  setTimeout(() => {
    console.error('Drain timeout — force exiting.');
    process.exit(1);
  }, 9000); // leave 1 second of headroom before Docker's SIGKILL
});
```

**Python (with signal module):**

```python
import signal
import sys
import time
from http.server import HTTPServer, BaseHTTPRequestHandler

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        time.sleep(0.5)   # simulate work
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b'done\n')

server = HTTPServer(('', 3000), Handler)
print('Listening on :3000')

def handle_sigterm(signum, frame):
    print('SIGTERM received — shutting down.')
    server.server_close()
    sys.exit(0)

signal.signal(signal.SIGTERM, handle_sigterm)
server.serve_forever()
```

**Go (using context and os/signal):**

```go
package main

import (
    "context"
    "log"
    "net/http"
    "os"
    "os/signal"
    "syscall"
    "time"
)

func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        time.Sleep(500 * time.Millisecond)
        w.Write([]byte("done\n"))
    })

    srv := &http.Server{Addr: ":3000", Handler: mux}

    go func() {
        if err := srv.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatalf("server error: %v", err)
        }
    }()
    log.Println("Listening on :3000")

    // Block until we receive SIGTERM or SIGINT
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGTERM, syscall.SIGINT)
    <-quit

    log.Println("SIGTERM received — draining...")
    ctx, cancel := context.WithTimeout(context.Background(), 9*time.Second)
    defer cancel()
    if err := srv.Shutdown(ctx); err != nil {
        log.Fatalf("shutdown error: %v", err)
    }
    log.Println("Graceful shutdown complete.")
}
```

The Go `http.Server.Shutdown()` method is purpose-built for this: it stops the listener, waits for active requests to complete, then returns.

### The init process solution: tini

If you do not want to patch your application (maybe it is a third-party binary, or your language runtime has complicated signal semantics), run it under a lightweight init process. **tini** is the canonical choice — it is a minimal init that:

- Registers signal handlers and forwards all signals to the child process group.
- Reaps zombie processes.
- Exits with the child's exit code, so container exit codes remain meaningful.

tini is so widely used that Docker ships it built-in. You can activate it without installing anything:

```bash
docker run --init myimage
```

Or in Compose:

```yaml
services:
  api:
    image: myimage
    init: true
```

When `--init` is set, Docker injects tini as PID 1. Your app runs as a child of tini, signals are forwarded correctly, and zombie reaping is handled automatically. This is the right default for apps that do not explicitly manage PID 1 duties themselves.

You can also install tini directly in the image if you need it without runtime flags (common in Kubernetes where you cannot easily set `--init`):

```dockerfile
FROM node:20-alpine

# Alpine ships tini in its package index
RUN apk add --no-cache tini

COPY package*.json ./
RUN npm ci --only=production
COPY . .

ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "server.js"]
```

The `--` separator tells tini to exec everything after it as the command. tini is PID 1; Node is its child; SIGTERM arrives at tini and is forwarded to Node.

### Restart policies

A container's restart policy governs what Docker does when the entrypoint process exits. There are four options:

| Policy | Behavior |
|---|---|
| `no` (default) | Never restart. |
| `on-failure[:N]` | Restart only if exit code is non-zero. Optionally limit to N retries. |
| `always` | Always restart, even on clean exit. Survives daemon restarts. |
| `unless-stopped` | Like `always`, but respects an explicit `docker stop` — does not restart if you manually stopped it. |

Setting a restart policy is not a substitute for graceful shutdown. If your app crashes mid-request every time SIGKILL lands and then restarts, you have a loop of data loss, not resilience. Fix the graceful shutdown first; use restart policies to recover from genuine unexpected crashes.

In Compose:

```yaml
services:
  worker:
    image: myworker
    restart: unless-stopped
```

### Healthchecks as lifecycle inputs

A HEALTHCHECK instruction tells Docker how to probe whether the running container is actually healthy. The result feeds the container's health status (`starting`, `healthy`, `unhealthy`), which orchestrators (Swarm, Kubernetes via its own probes) use to route traffic and schedule restarts.

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
  CMD ["wget", "-qO-", "http://localhost:3000/healthz"]
```

The flags:
- `--interval` — how often to run the check.
- `--timeout` — how long a single check attempt may take before it is considered failed.
- `--start-period` — grace window after container start during which failures do not count toward the retry limit (useful for slow-starting JVM apps).
- `--retries` — how many consecutive failures mark the container `unhealthy`.

In Compose, the `depends_on` / `condition: service_healthy` pattern from L08 relies on this healthcheck status to sequence startup. The lifecycle implication: if your healthcheck probe returns unhealthy *during* a graceful shutdown (because you have already stopped accepting new connections), that is fine and expected — the container should exit cleanly a moment later.

### The stop grace period

You can configure the SIGTERM-to-SIGKILL window in three places, from lowest to highest specificity:

**Dockerfile (applies to every run of this image, unless overridden):**
```dockerfile
STOPSIGNAL SIGTERM
```
This instruction can change which signal Docker sends first. Most of the time SIGTERM is correct; some apps (nginx, for example) prefer SIGQUIT for graceful shutdown. Check your application's documentation.

**`docker run`:**
```bash
docker run --stop-timeout 30 myimage
```

**Compose:**
```yaml
services:
  api:
    image: myimage
    stop_grace_period: 30s
```

Choose a grace period that is longer than your worst-case in-flight request. A web API with a 5-second max request timeout might need 10–15 seconds of grace to be safe. A batch worker processing 2-minute jobs might need 150 seconds — and that is fine, as long as you are deliberate about it.

The default 10 seconds is almost always too short for anything but the simplest stateless apps.

---

## The workflow (copy this)

Here is the end-to-end procedure for making a containerized service shut down gracefully. Work through it in order.

**1. Confirm your CMD/ENTRYPOINT is exec form.**

Open your Dockerfile. Any `CMD` or `ENTRYPOINT` destined for production must look like a JSON array:

```dockerfile
CMD ["node", "server.js"]          # correct
CMD node server.js                 # wrong — shell wrapper becomes PID 1
```

If you have a startup wrapper script, ensure the last line is `exec <yourapp>`.

**2. Verify PID 1 at runtime.**

Start the container and inspect what PID 1 actually is:

```bash
docker run -d --name myapp myimage
docker exec myapp ps aux
# PID 1 should be your app (or tini), not /bin/sh
```

If PID 1 is `/bin/sh` or `/bin/dash`, you have a shell-form CMD. Fix it before proceeding.

**3. Add (or verify) a SIGTERM handler in your application.**

Add the handler code appropriate to your language (see examples above). The handler should: stop the listener, drain in-flight requests, release DB connections, and call `exit(0)`. Install a safety-net timeout that exits slightly before the grace period expires.

**4. Test signal delivery manually.**

```bash
docker run -d --name myapp -p 3000:3000 myimage

# In a second terminal, send a request that takes several seconds:
curl http://localhost:3000/slow-endpoint &

# Immediately send SIGTERM:
docker stop myapp

# Watch the container logs — you should see:
# "SIGTERM received — draining..."
# "All connections closed — exiting."
# And the curl should complete successfully before the container stops.
```

If the curl request fails or you see SIGKILL in the logs, the handler is not working.

**5. Add or install tini if needed.**

If your app cannot easily register a SIGTERM handler (legacy code, third-party binary), add `--init` to your `docker run` or `init: true` to your Compose service, or install tini in the Dockerfile as shown above.

**6. Set an appropriate stop grace period.**

Measure your worst-case request/job duration. Set `stop_grace_period` in Compose (or `--stop-timeout` in docker run) to that duration plus a comfortable buffer. Update STOPSIGNAL if your app uses a non-default shutdown signal.

**7. Add a HEALTHCHECK.**

```dockerfile
HEALTHCHECK --interval=15s --timeout=5s --start-period=10s --retries=3 \
  CMD ["wget", "-qO-", "http://localhost:3000/healthz"]
```

Implement a `/healthz` endpoint in your app that returns 200 only when the app is ready to serve traffic.

**8. Set a restart policy.**

In Compose, add `restart: unless-stopped` (for daemons) or `restart: on-failure` (for workers where a clean exit means "done"). Do not use `always` for batch workers — they will restart after completing successfully.

---

## Produce the artifact

Below is a complete, copy-ready example: a Node.js HTTP server that handles SIGTERM gracefully, packaged with the correct Dockerfile and Compose configuration.

**`server.js`:**

```javascript
'use strict';

const http = require('http');

const SLOW_WORK_MS = 3000; // simulates a 3-second in-flight request

const server = http.createServer((req, res) => {
  console.log(`${req.method} ${req.url} — starting`);
  setTimeout(() => {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('Work complete\n');
    console.log(`${req.method} ${req.url} — done`);
  }, SLOW_WORK_MS);
});

server.listen(3000, () => {
  console.log('Server listening on :3000');
});

// --- Graceful shutdown ---

let shuttingDown = false;

function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;

  console.log(`${signal} received — draining connections...`);

  // Stop accepting new connections; fire callback when existing ones finish
  server.close(() => {
    console.log('All connections drained — exiting cleanly.');
    process.exit(0);
  });

  // Hard exit 1 second before Docker's SIGKILL would land
  // (assumes stop_grace_period is 15s in Compose)
  setTimeout(() => {
    console.error('Drain timeout — forcing exit.');
    process.exit(1);
  }, 14_000);
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT',  () => shutdown('SIGINT'));  // local Ctrl+C
```

**`Dockerfile`:**

```dockerfile
FROM node:20-alpine

# tini for proper signal forwarding and zombie reaping
RUN apk add --no-cache tini

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY server.js ./

# Expose the port (documentation; does not publish)
EXPOSE 3000

# Health probe — needs wget (included in alpine)
HEALTHCHECK --interval=15s --timeout=5s --start-period=5s --retries=3 \
  CMD wget -qO- http://localhost:3000/ || exit 1

# tini is PID 1; tini forwards signals to node
ENTRYPOINT ["/sbin/tini", "--"]
CMD ["node", "server.js"]
```

**`compose.yml`:**

```yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    restart: unless-stopped
    stop_grace_period: 15s   # matches our 14-second drain timeout
    init: true               # belt-and-suspenders if tini is not in image
```

**Demonstration procedure:**

```bash
# Build and start
docker compose up --build -d

# Confirm PID 1
docker compose exec api ps aux
# Expect: PID 1 = tini, PID ~6 = node

# Kick off a slow request in the background
curl http://localhost:3000/ &

# Immediately stop the container — within the 3-second slow-work window
docker compose stop api

# Expected output in logs:
# Server listening on :3000
# GET / — starting
# SIGTERM received — draining connections...
# GET / — done              <-- the in-flight request completed!
# All connections drained — exiting cleanly.

# The curl should print "Work complete" and exit 0 — not a connection reset.
docker compose logs api
```

If you see "Work complete" from curl and "exiting cleanly" in the logs, graceful shutdown is working.

---

## Pitfalls

**Pitfall 1: Shell form CMD — signals go to /bin/sh and die.**

`CMD node server.js` puts a shell at PID 1. SIGTERM hits the shell. The shell has no default handler for it. Your app never knows. Docker waits, gives up, and SIGKILL lands.

Fix: Always use exec-form JSON arrays for CMD and ENTRYPOINT in production images.

**Pitfall 2: Wrapper script without `exec` — same shell-trap problem.**

You switched to a wrapper script thinking that solved it:
```bash
#!/bin/sh
node server.js   # shell is still PID 1; node is a child
```

Without `exec`, the shell is PID 1 and your app is a child. Signals still do not reach it.

Fix: The last meaningful line of any wrapper script must be `exec node server.js` (or whatever your binary is). `exec` replaces the shell process in-place; your app inherits PID 1.

**Pitfall 3: Grace period shorter than actual work duration.**

You set `stop_grace_period: 5s` but your worker processes jobs that take 8 seconds. Every graceful stop becomes a SIGKILL after 5 seconds, dropping the job.

Fix: Measure your worst-case work unit duration. Set the grace period to that plus a generous buffer. For long-running batch jobs this might be minutes — that is acceptable and deliberate.

**Pitfall 4: The app calls exit(0) immediately on SIGTERM without draining.**

```javascript
process.on('SIGTERM', () => process.exit(0));  // drops in-flight requests
```

You handle the signal, but you exit without waiting for active connections to finish. In-flight requests see a connection reset.

Fix: Call `server.close(callback)` (or the equivalent in your framework) and only `process.exit` inside the callback. The callback fires after all active connections finish.

**Pitfall 5: Zombie accumulation because PID 1 does not reap.**

Your app spawns child processes (worker threads, shell commands via `exec`) and those children exit. Without a PID 1 that calls `wait()`, their process table entries linger. Over time this can exhaust the PID namespace.

Fix: Use tini (either `--init` flag or installed in the image). tini reaps zombies automatically.

**Pitfall 6: SIGTERM handler is asynchronous and a bug prevents it from resolving.**

Your drain code has a bug — maybe it awaits a database call that hangs. The handler fires but never finishes. SIGKILL still lands.

Fix: The safety-net timeout inside your SIGTERM handler is critical. It must fire before Docker's SIGKILL. Make it `(grace_period_ms - buffer_ms)` and call `process.exit(1)` unconditionally when it fires. This is your circuit-breaker.

**Pitfall 7: `restart: always` on a batch worker.**

The worker completes its job and exits with code 0. `restart: always` immediately restarts it — now it has no job, maybe loops, maybe errors, maybe consumes resources pointlessly.

Fix: Use `restart: on-failure` for workers that exit cleanly when finished, or manage them with a proper job queue and do not rely on restart policy for job dispatch.

**Pitfall 8: Trusting `depends_on` alone for readiness, then being surprised by shutdown order.**

This is the mirror of the startup problem from L08. On `docker compose down`, Compose sends SIGTERM to all services roughly simultaneously. If your API tries to write to the database during its drain phase, but the database container has already exited, the drain fails.

Fix: In Compose, `depends_on` does not control teardown order. Design your drain logic to tolerate upstream unavailability (e.g., flush to local disk or queue if DB is gone) and keep grace periods shorter for downstream services than for upstream ones.

---

## Terms used

**PID 1** — The first process in a Linux process namespace. It has special kernel treatment: signals with no registered handler are silently dropped (not the default kill behavior), and it is responsible for reaping zombie child processes by calling `wait()`.

**SIGTERM** — Signal number 15. The standard "please exit" signal. Can be caught and handled by the application. Docker sends this as the first step of `docker stop`.

**SIGKILL** — Signal number 9. Sent by the kernel; cannot be caught, ignored, or blocked. Immediately terminates the process. Docker sends this after the stop grace period expires if the process has not exited.

**SIGINT** — Signal number 2. Sent by Ctrl+C in a terminal. Often handled alongside SIGTERM in graceful shutdown logic.

**exec form** — The Dockerfile `CMD`/`ENTRYPOINT` syntax using a JSON array: `CMD ["node", "server.js"]`. Docker calls `execve` directly with this array; no shell is involved. The named binary becomes PID 1.

**shell form** — The Dockerfile syntax without brackets: `CMD node server.js`. Docker runs `/bin/sh -c "node server.js"`. The shell becomes PID 1; your app is a child process.

**tini** — A minimal init process designed for containers. It forwards signals to its child process group and reaps zombie processes. Included in Docker and activatable with `--init`. Also installable directly in an image.

**init process** — PID 1 in a process namespace. Its responsibilities include signal forwarding and zombie reaping. In normal Linux systems this is `systemd` or `sysvinit`. In containers, it is your app (ideally) or tini.

**stop grace period** — The time Docker waits between sending SIGTERM and sending SIGKILL. Default 10 seconds. Configurable with `--stop-timeout`, `stop_grace_period` in Compose, or `STOPSIGNAL` in Dockerfile.

**STOPSIGNAL** — A Dockerfile instruction that overrides which signal Docker sends first (instead of SIGTERM). Useful for apps like nginx that prefer SIGQUIT for graceful shutdown.

**zombie process** — A process that has exited but whose entry remains in the process table because its parent has not called `wait()` to collect its exit status. Zombies waste PIDs but otherwise consume no resources.

**restart policy** — A Docker daemon setting (`no`, `on-failure`, `always`, `unless-stopped`) that controls whether and when the daemon automatically restarts a container after its entrypoint process exits.

**HEALTHCHECK** — A Dockerfile instruction (and Compose key) that defines a probe command Docker runs periodically to determine whether the container is healthy. The result (healthy / unhealthy / starting) is used by orchestrators to route traffic and trigger restarts.

**drain** — The act of finishing in-flight work (completing open HTTP connections, finishing the current database write, flushing a buffer) before exiting. The core activity of graceful shutdown.

**`server.close(callback)`** — A Node.js method that stops the HTTP server from accepting new connections and calls `callback` once all existing connections have ended. The idiomatic way to drain a Node.js server on SIGTERM.

**`exec` (shell builtin)** — Replaces the current shell process with a new process via `execve`. Used at the end of wrapper scripts so the application inherits PID 1 rather than being a child of the shell.

---

## Going deeper

You have now closed the loop on what happens *inside* a single container at the moment of termination. The natural next question is: who decides *when* to terminate it?

At the single-host scale, you make that call manually — `docker stop`, `docker compose down`. At fleet scale, an orchestrator makes it on your behalf: Kubernetes sends SIGTERM during rolling updates, scale-downs, and node drains; AWS ECS does the same during task replacements. The mechanisms are identical — the orchestrator is just another caller of the container lifecycle API — but the timing, concurrency, and consequences operate at a much larger scale.

**L10 — Registries and the Path to Orchestration** closes the curriculum by showing how images travel from your local build to a registry, how digest-pinned deployments give you reproducible rollouts, and how every single-host concept you have learned — layers, multi-stage builds, signals, healthchecks, Compose services — maps directly onto the declarative primitives of orchestration systems like Kubernetes. Understanding graceful shutdown is the prerequisite; L10 shows you the system that will be calling `docker stop` a thousand times a day on your behalf.
