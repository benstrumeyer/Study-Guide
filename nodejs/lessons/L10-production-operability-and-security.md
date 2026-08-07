# Production Operability, Security, and Graceful Shutdown
> **The architect rung**: turning a working service into one that can be deployed, observed, secured, and shut down cleanly under an orchestrator.

**Tier:** Master  ·  **Lesson handle:** Take a service to production-ready: implement graceful SIGTERM shutdown with connection draining and a bounded timeout, add readiness/liveness endpoints and structured request logging with correlation IDs, harden inputs and dependencies, and document the runbook a teammate would use to debug it at 3 a.m.

---

## Intuition

Imagine a busy restaurant kitchen. When the inspector walks in to shut it down, a bad kitchen panics — plates drop, food goes cold mid-cook. A good kitchen calls "last orders," finishes what's on the pass, stops seating new arrivals, and hands over a clean space.

Your Node service is that kitchen; Kubernetes (or any orchestrator) is the inspector. It sends `SIGTERM` when it wants to replace your container, scale down a node, or roll out a new version. Exit immediately and in-flight requests die mid-response. Never exit and the orchestrator escalates to `SIGKILL`.

Production operability is everything your service does to behave predictably when it starts, runs, strains under load, and stops. Security is the discipline of not trusting anything — env vars, request bodies, your own dependencies — until validated. Observability is leaving enough breadcrumbs that a teammate who has never seen your code can tell what went wrong at 3 a.m.

None of this requires a framework or a cloud platform. All of it is habits layered on the primitives from Lessons 1–9.

---

## What's Actually Happening

### The container lifecycle

Containers in Kubernetes (and similar orchestrators) follow a well-defined termination path:

1. `Running` — your app is up; the readiness probe passes; traffic flows in.
2. Rolling update triggered — orchestrator creates a new pod.
3. Old pod receives `SIGTERM` — delivered to PID 1 inside the container.
4. Orchestrator waits `terminationGracePeriodSeconds` (default 30 s, configurable).
5. If the process is still alive after the grace period, orchestrator sends `SIGKILL`. No more chances.

Your job between steps 3 and 5: stop accepting new connections, drain existing ones, release resources, and exit cleanly with code 0.

```mermaid
sequenceDiagram
    participant K8s as Orchestrator
    participant App as Node process (PID 1)
    participant LB as Load balancer
    participant DB as DB pool
    K8s->>App: SIGTERM
    App->>App: setReady(false)
    LB-->>App: readiness probe fails → removed from rotation
    App->>App: server.close() + close idle keep-alives
    App->>App: in-flight requests finish (bounded timeout)
    App->>DB: pool.end()
    App->>K8s: exit(0)
    Note over K8s,App: If still alive after grace period → SIGKILL
```

**The whole shutdown dance is: stop being routable, stop accepting, drain, release, exit — all inside the orchestrator's grace window.**

If your Node process is not PID 1 in the container (e.g., it's started by `npm start`, which is a shell), `SIGTERM` may never reach it. That is why you should always use `CMD ["node", "server.js"]` in your Dockerfile, not `CMD ["npm", "start"]`.

### What "draining" means

An HTTP/1.1 server uses keep-alive connections — one TCP connection serves many sequential requests. When you call `server.close()`, Node stops accepting *new* connections but keeps existing ones open until the other side closes them or you destroy them. A long-polling client or a poorly configured load balancer can hold a connection open indefinitely, blocking your shutdown.

> **Common misconception:** `server.close()` terminates existing connections. It does not — it only stops *new* accepts. Without explicitly closing idle keep-alive connections, shutdown can hang until the orchestrator SIGKILLs you.

The pattern that actually works:

```
receive SIGTERM
  → server.close()           // stop accepting new TCP accepts
  → close idle keep-alives   // tell/force keep-alive clients to drop
  → track in-flight requests // count them down as each response finishes
  → when count reaches 0 (or timeout fires) → close DB pool → process.exit(0)
```

The bounded timeout is non-negotiable. If a client never closes, you cannot wait forever — your orchestrator's grace window is finite.

### Health probes

Kubernetes uses two main probes, and they answer different questions:

| | Liveness | Readiness |
|---|---|---|
| Question | Is this process worth keeping? | Should traffic route here right now? |
| On failure | Container restarted | Removed from load-balancer rotation (not restarted) |
| Should check | Local process health only (event loop alive) | May include critical dependencies (DB reachable, cache warm) |
| Cost | Dirt cheap, no external I/O | Can be heavier |

During startup and shutdown, you flip readiness to `false` before you stop accepting work.

A third probe, **startup probe**, guards slow-starting processes — it runs until success, then hands off to liveness. Useful for services with long migration phases.

> **Common misconception:** liveness probes should verify the database connection. They should not — a slow database would then restart a perfectly healthy pod, and every pod at once, turning a dependency slowdown into a restart storm.

### Structured logging and correlation IDs

`console.log('user created')` tells you nothing useful in production. You cannot query it, correlate it with the request that triggered it, or aggregate it across instances.

Structured logging emits JSON objects per log line:

```json
{
  "level": "info",
  "timestamp": "2026-06-13T02:14:33.221Z",
  "requestId": "a3f9b2c1",
  "userId": "u_9182",
  "msg": "user created",
  "durationMs": 47
}
```

A log aggregator (Datadog, Loki, CloudWatch Logs Insights) can now filter by `requestId` and reconstruct the full lifecycle of a single request across services. That `requestId` is a correlation ID — generated at the edge (load balancer or API gateway) and threaded through every log line and outbound request header (`X-Request-ID`, or `traceparent` for OpenTelemetry).

In Node, you propagate the correlation ID with `AsyncLocalStorage` (available since Node 12/13, stable since Node 16). Without it, you would have to pass the request object through every function call in the stack — fragile and intrusive.

### Metrics and tracing

Logs answer "what happened." Metrics answer "how often and how fast." Traces answer "which path did this request take through the system."

The industry has largely converged on **OpenTelemetry** as the vendor-neutral standard for all three. Your Node service emits OTLP (OpenTelemetry Protocol) to a collector, which forwards to whatever backend you use (Jaeger, Tempo, Prometheus, Datadog, etc.). Import `@opentelemetry/sdk-node` and instrument at the boundary level — HTTP in/out, database queries, cache hits. Internal pure functions don't need instrumentation.

Key metrics to expose on a `/metrics` endpoint (Prometheus format):
- `http_requests_total` — counter, labeled by method, route, status code.
- `http_request_duration_seconds` — histogram, labeled by method, route.
- `nodejs_event_loop_lag_seconds` — gauge; the single most important signal of a Node service under stress (covered in depth in Lesson 9).
- `process_open_fds`, `process_heap_bytes` — resource hygiene signals.

### Configuration and secrets

Configuration belongs in the environment, not in code. This is the Twelve-Factor App principle, for three concrete reasons:

1. Secrets in source code end up in version control. Version control is not a secrets manager.
2. The same image must run in dev, staging, and production with different configs — you cannot rebuild the image per environment.
3. Secrets must be rotatable without a code deploy.

At startup, read all required env vars and fail fast if any are missing:

```js
function requireEnv(name) {
  const val = process.env[name];
  if (!val) throw new Error(`Missing required environment variable: ${name}`);
  return val;
}

const config = {
  port: Number(process.env.PORT) || 3000,
  dbUrl: requireEnv('DATABASE_URL'),
  jwtSecret: requireEnv('JWT_SECRET'),
};
```

Never log secret values, even at debug level. If your log aggregator is compromised, your secrets are compromised.

### Supply-chain security

`node_modules` is a surface area measured in gigabytes. `npm audit` scans your dependency tree against the npm advisory database and reports known CVEs. Run it in CI; treat high-severity advisories as blocking.

Beyond `npm audit`:

- **Lock your lockfile.** Commit `package-lock.json` or `yarn.lock`. Use `npm ci` in production builds — it installs exactly what the lockfile says, no drift.
- **Review transitive dependencies.** `npm ls <package>` shows every path through the dependency graph that reaches a package. If an unfamiliar package has a high-severity CVE, trace back to the direct dependency that pulled it in and decide whether to pin, replace, or remove.
- **Minimize your attack surface.** Every dependency is code you are responsible for but did not write. Use built-in Node APIs when sufficient; audit new dependencies before adding them.
- **Separate `devDependencies`.** In your production Docker image, run `npm ci --omit=dev`. Testing frameworks, linters, and build tools have no business running in production containers.

### Input validation and injection

Every byte that arrives over the network is untrusted until validated. This is not paranoia; it is the correct default.

**Schema validation.** Use a library (Zod, Ajv, Joi — verify current community status) to declare the shape of every incoming request body, query parameter, and header. Validate before the data touches your business logic; return 400 on failure. Never pass unvalidated input to a database query, a shell command, a template renderer, or a file path.

**SQL injection.** Use parameterized queries or an ORM that parameterizes by default. Never build a SQL string by concatenating user input. It remains the most consistently exploited class of vulnerability in web services, decade after decade.

**Path traversal.** If you accept a filename from a user and use it to read a file, a `../../../etc/passwd` path can escape your intended directory. Use `path.resolve` to expand the path, then assert it starts with your expected base directory before opening.

**Prototype pollution.** JavaScript's prototype chain is a global mutable structure. A crafted payload like `{"__proto__": {"isAdmin": true}}` can, in vulnerable code, set a property on `Object.prototype`, affecting every object in the process. Defenses: strip `__proto__`, `constructor`, and `prototype` keys at the schema-validation layer; use `Object.create(null)` for dictionaries that accumulate user-controlled keys.

**ReDoS (Regular Expression Denial of Service).** A regex with pathological backtracking can be fed a crafted string that causes exponential CPU time. The event loop blocks; the service is effectively down. Audit regexes that run on user-supplied input and prefer simple, linear-time patterns. Tools like `safe-regex` (verify current availability) can flag catastrophic backtracking. Rule of thumb: nested quantifiers (`(a+)+`) are suspect.

**Safe defaults.** Use the `helmet` middleware (verify current docs) in Express/Fastify apps to set HTTP security headers by default: `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Strict-Transport-Security`. These protect against a class of browser-based attacks.

### Running as non-root

Containers run as root by default. If an attacker achieves remote code execution in your process, root gives them full access to the container filesystem and, depending on runtime configuration, potentially the host. Add to your Dockerfile:

```dockerfile
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser
USER appuser
```

This does not stop a determined attacker, but it raises the bar significantly and is required in many regulated environments. Ports below 1024 are privileged — if you need port 80, put a reverse proxy (nginx, a Kubernetes Service) in front of your Node process on port 3000.

### Runtime patching

Node releases follow a predictable LTS schedule. Even-numbered major versions (18, 20, 22…) become LTS; odd numbers are current/short-term. Security patches land in LTS lines for several years. Verify the current schedule at nodejs.org/en/about/previous-releases.

Your responsibility:
- Pin to an LTS version in your Dockerfile (`FROM node:22-alpine`, not `FROM node:latest`).
- Subscribe to the Node.js security release announcements mailing list or GitHub advisories.
- Update the pinned version when security releases land. Automate this with Dependabot or Renovate.

### Resilience patterns

A service that talks to external dependencies (databases, downstream APIs, caches) will eventually encounter those dependencies being slow or unavailable. Three patterns cover the common cases:

**Timeouts.** Every outbound call must have a deadline. A database query that takes 30 seconds is not a slow query; it is a failure tying up your request for 30 seconds. Set timeouts at the client level. Node's built-in `fetch` and `http.request` accept an `AbortSignal` to enforce deadlines.

**Retries with exponential backoff and jitter.** If a downstream call fails transiently, retry — but not immediately, and not at a fixed interval. Immediate retries pile onto an already-struggling dependency; fixed intervals create synchronized thundering herds across your instances. Exponential backoff with jitter spreads retries over time. Retry only idempotent operations (GET, DELETE, PUT with the same body) or operations you have made idempotent by design (idempotency key).

**Circuit breakers.** If a downstream service is erroring at a high rate, retrying is futile and expensive. A circuit breaker tracks error rates over a time window and fails fast when they exceed a threshold. Libraries like `opossum` (verify current status) implement this. The circuit breaker is what lets your service degrade gracefully rather than pile up resource-exhausting in-flight requests when a dependency is down.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: error rate over threshold
    Open --> HalfOpen: cool-down period elapses
    HalfOpen --> Closed: probe request succeeds
    HalfOpen --> Open: probe request fails
    note right of Open: calls fail fast, downstream not touched
```

**A circuit breaker cycles Closed → Open → Half-Open, spending outages failing fast instead of stacking up doomed requests.**

---

## The Workflow (copy this)

This is the procedure to take an existing Express-style HTTP service to production-ready. Work through it top to bottom. Each step is independent enough to commit separately.

**1. Ensure PID 1 is Node**

In your `Dockerfile`, replace any `CMD ["npm", "start"]` or shell-form `CMD npm start` with:
```dockerfile
CMD ["node", "src/server.js"]
```
Verify with `docker inspect <image> | jq '.[0].Config.Cmd'`.

**2. Implement graceful SIGTERM shutdown**

```js
// src/shutdown.js
const SHUTDOWN_TIMEOUT_MS = 20_000; // stay under the orchestrator's grace period

export function setupGracefulShutdown(server, { onDrain } = {}) {
  let isShuttingDown = false;

  async function shutdown(signal) {
    if (isShuttingDown) return;
    isShuttingDown = true;

    console.log(JSON.stringify({ level: 'info', msg: `${signal} received, shutting down` }));

    // Drop idle keep-alive connections so server.close() can complete (Node 18.2+)
    server.closeIdleConnections?.();

    const forceExit = setTimeout(() => {
      console.log(JSON.stringify({ level: 'error', msg: 'Shutdown timeout reached, forcing exit' }));
      process.exit(1);
    }, SHUTDOWN_TIMEOUT_MS);
    forceExit.unref(); // don't let this timer keep the process alive

    try {
      await new Promise((resolve, reject) => server.close(err => err ? reject(err) : resolve()));
      if (onDrain) await onDrain(); // close DB pools, flush buffers, etc.
      console.log(JSON.stringify({ level: 'info', msg: 'Shutdown complete' }));
      clearTimeout(forceExit);
      process.exit(0);
    } catch (err) {
      console.log(JSON.stringify({ level: 'error', msg: 'Error during shutdown', error: String(err) }));
      process.exit(1);
    }
  }

  process.on('SIGTERM', () => shutdown('SIGTERM'));
  process.on('SIGINT',  () => shutdown('SIGINT'));
}
```

In your server entrypoint:
```js
import { setupGracefulShutdown } from './shutdown.js';
import { pool } from './db.js'; // whatever your DB client is

const server = app.listen(config.port, () => {
  console.log(JSON.stringify({ level: 'info', msg: `Listening on ${config.port}` }));
});

setupGracefulShutdown(server, {
  onDrain: () => pool.end(), // close DB pool after server stops accepting
});
```

**3. Add health/readiness endpoints**

```js
// src/health.js
let isReady = false;

export function setReady(value) { isReady = value; }

export function registerHealthRoutes(app) {
  // Liveness: is the process alive? Keep this dirt cheap.
  app.get('/healthz/live', (_req, res) => {
    res.status(200).json({ status: 'ok' });
  });

  // Readiness: is this instance ready for traffic?
  app.get('/healthz/ready', async (_req, res) => {
    if (!isReady) {
      return res.status(503).json({ status: 'not ready' });
    }
    // Optionally: check DB connectivity here (not for liveness, fine for readiness)
    res.status(200).json({ status: 'ok' });
  });
}
```

In your server startup sequence:
```js
import { setReady, registerHealthRoutes } from './health.js';

registerHealthRoutes(app);

// Only flip ready after initialization is complete
await initializeDatabase();
setReady(true);

// Flip ready to false before shutdown begins
process.on('SIGTERM', () => setReady(false));
```

**4. Add structured logging with correlation IDs**

```js
// src/logger.js
import { AsyncLocalStorage } from 'async_hooks';

export const requestContext = new AsyncLocalStorage();

export function log(level, msg, fields = {}) {
  const ctx = requestContext.getStore() ?? {};
  process.stdout.write(JSON.stringify({
    level,
    timestamp: new Date().toISOString(),
    ...ctx,
    msg,
    ...fields,
  }) + '\n');
}

// src/middleware/requestLogger.js
import { randomUUID } from 'crypto';
import { requestContext, log } from '../logger.js';

export function requestLogger(req, res, next) {
  const requestId = req.headers['x-request-id'] ?? randomUUID();
  const start = Date.now();

  res.setHeader('X-Request-ID', requestId);

  requestContext.run({ requestId }, () => {
    res.on('finish', () => {
      log('info', 'request completed', {
        method: req.method,
        path: req.path,
        statusCode: res.statusCode,
        durationMs: Date.now() - start,
      });
    });
    next();
  });
}
```

Register `requestLogger` as your first middleware, before routes. Now any `log()` call anywhere in the request's async call chain automatically picks up the `requestId`.

**5. Validate all inputs at the boundary**

Using Zod as an example (verify current API):
```js
import { z } from 'zod';

const CreateUserSchema = z.object({
  email: z.string().email().max(254),
  age: z.number().int().min(13).max(120),
  username: z.string().min(3).max(32).regex(/^[a-z0-9_-]+$/i),
});

app.post('/users', async (req, res, next) => {
  const parsed = CreateUserSchema.safeParse(req.body);
  if (!parsed.success) {
    return res.status(400).json({ error: 'Invalid input', details: parsed.error.issues });
  }
  const { email, age, username } = parsed.data; // guaranteed valid shape
  // ...
});
```

This is the validation layer. Downstream code (service layer, database layer) receives typed, validated data and should not need to re-validate.

**6. Audit and lock dependencies**

```bash
# In CI, fail the build if audit finds high-severity issues
npm audit --audit-level=high

# In production Dockerfile, install only production deps
RUN npm ci --omit=dev
```

Add a weekly `npm audit` to your CI pipeline as a scheduled job, not just on push — new CVEs are discovered against existing versions.

**7. Add resilience to outbound calls**

```js
// src/lib/fetchWithTimeout.js
export async function fetchWithTimeout(url, options = {}, timeoutMs = 5000) {
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), timeoutMs);
  try {
    const res = await fetch(url, { ...options, signal: controller.signal });
    return res;
  } finally {
    clearTimeout(timer);
  }
}
```

For retry with exponential backoff:
```js
export async function withRetry(fn, { maxAttempts = 3, baseDelayMs = 100 } = {}) {
  let lastError;
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (err) {
      lastError = err;
      if (attempt < maxAttempts) {
        const jitter = Math.random() * baseDelayMs;
        const delay = baseDelayMs * 2 ** (attempt - 1) + jitter;
        await new Promise(r => setTimeout(r, delay));
      }
    }
  }
  throw lastError;
}
```

**8. Run as non-root in Docker**

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY src/ ./src/

RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser
USER appuser

EXPOSE 3000
CMD ["node", "src/server.js"]
```

---

## Produce the Artifact

Below is the skeleton of a production-ready service. Fill in the business logic sections marked `// YOUR CODE HERE`.

```js
// src/server.js
import express from 'express';
import { requestLogger } from './middleware/requestLogger.js';
import { registerHealthRoutes, setReady } from './health.js';
import { setupGracefulShutdown } from './shutdown.js';
import { log } from './logger.js';
import { requireEnv } from './config.js';

// --- Config (fail fast on missing secrets) ---
const config = {
  port: Number(process.env.PORT) || 3000,
  dbUrl: requireEnv('DATABASE_URL'),
  // jwtSecret: requireEnv('JWT_SECRET'),
};

// --- App setup ---
const app = express();
app.use(express.json({ limit: '1mb' })); // explicit body size limit
app.use(requestLogger);                  // correlation IDs + request logs
registerHealthRoutes(app);

// --- Routes ---
// YOUR CODE HERE: import and mount your routers
// app.use('/users', usersRouter);

// --- Unhandled error middleware (must be last, 4-arg signature) ---
app.use((err, _req, res, _next) => {
  log('error', 'Unhandled error', { error: err.message, stack: err.stack });
  res.status(err.status ?? 500).json({ error: 'Internal server error' });
});

// --- Startup sequence ---
async function start() {
  // YOUR CODE HERE: await DB pool init, cache warmup, migrations, etc.
  // await initializeDatabase(config.dbUrl);

  const server = app.listen(config.port, () => {
    log('info', 'Service started', { port: config.port });
  });

  // Flip readiness only after full initialization
  setReady(true);

  // Wire graceful shutdown
  setupGracefulShutdown(server, {
    onDrain: async () => {
      setReady(false); // stop readiness probe first
      // YOUR CODE HERE: await pool.end(), await cache.quit(), etc.
    },
  });
}

start().catch(err => {
  log('error', 'Failed to start', { error: err.message });
  process.exit(1);
});
```

```
src/
  server.js          ← entrypoint (above)
  config.js          ← requireEnv helper
  logger.js          ← AsyncLocalStorage + log()
  health.js          ← /healthz/live + /healthz/ready
  shutdown.js        ← setupGracefulShutdown
  middleware/
    requestLogger.js ← correlation ID + request/response log
  routes/
    ...              ← your business routes
  lib/
    fetchWithTimeout.js
    withRetry.js
Dockerfile
.dockerignore
package.json
package-lock.json    ← committed, never gitignored
```

**The runbook** (write this in your repo's `docs/runbook.md` — the artifact a teammate uses at 3 a.m.):

```markdown
# Service Runbook

## High error rate (5xx spike)
1. Check `GET /healthz/ready` — if 503, the pod has already removed itself from rotation.
2. Query logs for `level=error` filtered by the time window.
3. Look for a common `requestId` pattern — if all errors share a downstream call, check the dependency.
4. Check circuit breaker metrics: `circuit_breaker_state{name="downstream"}`.

## High latency
1. Check event-loop lag metric (`nodejs_event_loop_lag_seconds`). If >100ms, CPU is saturated.
2. Check `http_request_duration_seconds` histogram by route — which route is slow?
3. Check database query duration if route hits DB.

## Memory leak suspected
1. Pull heap snapshots from the `/debug` admin endpoint (restrict to internal network only).
2. Compare two snapshots taken 10 minutes apart using Chrome DevTools Memory panel.
3. Look for objects accumulating in the "Objects allocated between snapshots" view.

## Deployment rollback
1. `kubectl rollout undo deployment/<service-name>` triggers a new rollout to the previous ReplicaSet.
2. Monitor `/healthz/ready` on new pods before declaring success.

## Secret rotation
1. Update the secret in the secrets manager (Vault / AWS Secrets Manager / Kubernetes Secret).
2. Trigger a rolling restart: `kubectl rollout restart deployment/<service-name>`.
3. The new pods read the updated env var at startup; old pods drain and exit.
```

---

## Pitfalls

**Pitfall 1: Not being PID 1, so SIGTERM never arrives**

If you start Node via `npm start` inside a container, the shell (or npm) is PID 1. `SIGTERM` goes to the shell, which may not forward it to Node. The process hangs until the orchestrator sends `SIGKILL`.

Fix: Use the exec form `CMD ["node", "server.js"]` in your Dockerfile. Verify your process receives `SIGTERM` with `docker stop <container>` and watching logs.

---

**Pitfall 2: `server.close()` waits forever on keep-alive connections**

A load balancer or client holding connections open prevents `server.close()` from ever calling its callback. The shutdown hangs; the orchestrator eventually SIGKILLs the process.

Fix: Call `server.closeIdleConnections()` (Node 18.2+) when shutdown begins, and keep the bounded timeout firing `process.exit(1)` as a backstop. On older Node, track open sockets yourself and `socket.destroy()` them after a delay — libraries like `http-terminator` (verify current status) automate this.

---

**Pitfall 3: Readiness and liveness probes checking the same thing**

Teams often copy-paste the liveness probe URL for readiness or vice versa. If your liveness probe queries the database and the database is slow, Kubernetes restarts a healthy pod unnecessarily, causing a cascading restart loop.

Fix: Liveness = "is the event loop alive?" (no external I/O). Readiness = "can I handle real traffic right now?" (may include dependency checks). Use separate routes.

---

**Pitfall 4: Logging secrets accidentally**

A `console.log(config)` or `console.log(req.headers)` at debug level can dump `Authorization` headers, database connection strings, or JWT secrets into your log aggregator.

Fix: Sanitize objects before logging — maintain an explicit allowlist of fields you log from `config` and `req.headers`. Never log the full `req` or `res` objects.

---

**Pitfall 5: Blocking the event loop during shutdown**

If your `onDrain` callback does a large synchronous operation (e.g., flushing a massive in-memory buffer synchronously), the event loop is blocked and no in-flight requests can complete during that window.

Fix: All cleanup operations must be async and yield to the event loop regularly. If you have a large buffer to flush, write it in chunks with `setImmediate` or streams (Lesson 6 covers this in depth).

---

**Pitfall 6: Prototype pollution via merge utilities**

`JSON.parse('{"__proto__": {"isAdmin": true}}')` does not itself pollute `Object.prototype` — it creates an ordinary own property named `__proto__`. The pollution happens when a deep-merge, clone, or property-copy utility later walks that object and assigns through the prototype chain.

Fix: At your schema validation layer (Zod, Ajv, etc.), explicitly reject or strip keys named `__proto__`, `constructor`, and `prototype`. Use `Object.create(null)` for hash maps that accumulate untrusted keys, and vet any deep-merge dependency.

---

**Pitfall 7: Retrying non-idempotent operations**

Retrying a `POST /payments` that timed out can create duplicate charges. The timeout means you don't know if the first attempt succeeded.

Fix: Design non-idempotent operations to accept an idempotency key (a UUID generated client-side). The server stores the key and returns the cached result on replay. Only then is it safe to retry on timeout.

---

**Pitfall 8: Putting all signals in one `process.on('uncaughtException', ...)` and swallowing errors**

```js
// DO NOT DO THIS
process.on('uncaughtException', (err) => {
  console.error('Uncaught:', err);
  // ... and then continue running
});
```

After an uncaught exception, the process is in an undefined state. The Lesson 7 principle stands: log, attempt graceful shutdown, then exit. Swallowing exceptions and continuing is how services accumulate silent corruption.

Fix: Use `uncaughtException` and `unhandledRejection` only to log and trigger the same graceful shutdown path you use for `SIGTERM`.

---

## Terms Used

**SIGTERM** — POSIX signal 15; the standard "please exit now" signal sent by orchestrators and `kill`. Unlike `SIGKILL`, it can be caught and handled.

**SIGKILL** — POSIX signal 9; cannot be caught or handled; the process is terminated immediately by the OS. Orchestrators send this after the grace period expires.

**Graceful shutdown** — Stopping new work, draining in-flight work, releasing resources, and exiting cleanly in response to SIGTERM, rather than dying abruptly.

**Connection draining** — The period during shutdown when the server stops accepting new TCP connections but continues processing requests on existing connections until they complete.

**Liveness probe** — An orchestrator health check that determines whether to restart a container. Should be cheap and test only local process health.

**Readiness probe** — An orchestrator health check that determines whether to route traffic to a container. May test dependency connectivity.

**Structured logging** — Emitting log records as machine-parseable objects (typically JSON) rather than free-form strings, enabling filtering, aggregation, and correlation in a log management system.

**Correlation ID / Request ID** — A unique identifier attached to a request at the edge and propagated through all log lines and outbound calls for that request, enabling full request tracing in distributed systems.

**AsyncLocalStorage** — A Node built-in (from `async_hooks`) that provides context storage scoped to an async call chain, analogous to thread-local storage in threaded runtimes.

**OpenTelemetry (OTEL)** — A vendor-neutral observability framework and protocol for collecting metrics, logs, and traces from applications.

**Twelve-Factor App** — A methodology for building software-as-a-service applications; Factor III specifies storing config in the environment, not in code.

**npm audit** — A built-in npm command that checks your dependency tree against the npm advisory database for known security vulnerabilities (CVEs).

**Prototype pollution** — A JavaScript attack where a crafted payload (e.g., `{"__proto__": {"admin": true}}`) sets properties on `Object.prototype`, affecting all objects in the process.

**ReDoS** — Regular Expression Denial of Service; a vulnerability where a crafted input causes pathological backtracking in a regex, blocking the event loop.

**Circuit breaker** — A resilience pattern that tracks downstream failure rates and "opens" (fails fast) for a period when those rates exceed a threshold, preventing resource exhaustion during dependency outages.

**Exponential backoff with jitter** — A retry strategy where the wait between retries grows exponentially and is randomized ("jittered") to prevent synchronized thundering-herd retries across many clients.

**Idempotency key** — A client-generated unique key sent with a non-idempotent request, allowing the server to de-duplicate retried requests safely.

**Thundering herd** — A failure mode where many clients or instances retry at the same time, overwhelming a recovering dependency.

**PID 1** — Process ID 1 in a Linux namespace; the init process, which receives all signals directed to the container. Your Node process should be PID 1 in production containers.

**Supply-chain attack** — A security attack that targets the dependencies of a project rather than the project itself (e.g., a malicious package published to npm).

---

## Going Deeper

You have now touched every major dimension of production Node: lifecycle, observability, security, and resilience. The natural directions from here:

**OpenTelemetry instrumentation in depth.** The `@opentelemetry/sdk-node` auto-instrumentation package can patch `http`, `net`, `dns`, popular database clients, and Express/Fastify with zero manual code — adding spans and metrics automatically. Study the OTLP specification and learn how to configure sampling to control costs at scale.

**Container and Kubernetes security hardening.** Read the CIS Kubernetes Benchmark and the OWASP Kubernetes Security Cheat Sheet. Explore security contexts (`readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, `seccompProfile`), Pod Security Admission, and network policies.

**Distributed tracing and service meshes.** When you have multiple services, traces that span service boundaries require propagating the W3C `traceparent` header. A service mesh (Istio, Linkerd) can inject trace headers transparently, provide mTLS between services, and enforce traffic policies without application code changes.

**Rate limiting and abuse prevention.** A production API needs rate limiting (token bucket or sliding window, per IP or per authenticated identity) to prevent DoS and brute-force attacks. Explore middleware options for your framework and understand the distributed rate-limiting problem when running multiple instances.

**Secrets management systems.** Environment variables are a good start, but a proper secrets manager (HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager) adds access control, audit logging, automatic rotation, and dynamic short-lived credentials. Study the Node.js SDKs for your platform's secrets manager and the pattern of fetching secrets at startup versus mid-flight rotation.

This is the master rung — not because there is nothing left to learn, but because you now have the vocabulary and habits to identify what you don't know and know where to look. The rest is mileage.

---

## Check yourself

1. Walk through what happens between an orchestrator sending SIGTERM and sending SIGKILL. What must your process do in that window, and in what order?
2. Why must liveness and readiness probes check different things? What goes wrong if liveness checks the database?
3. `server.close()` was called on SIGTERM but the process hung until SIGKILL. Name two likely causes and the fix for each.
4. Why is it unsafe to retry a timed-out `POST /payments`, and what design change makes it safe?
5. How does a `{"__proto__": {"isAdmin": true}}` payload actually end up polluting `Object.prototype`, given that `JSON.parse` alone doesn't do it?

<details><summary>Answers</summary>

1. The orchestrator waits `terminationGracePeriodSeconds` (default 30 s). In that window: flip readiness to false (leave load-balancer rotation), stop accepting new connections (`server.close()`), close idle keep-alives, let in-flight requests finish under a bounded timeout, release resources (DB pools, buffers), then `process.exit(0)`. Miss the window and you get SIGKILL mid-request.
2. Liveness failure restarts the container; readiness failure only removes it from rotation. If liveness checks the DB, a slow database restarts healthy pods — every pod at once — turning a dependency slowdown into a cascading restart loop. Liveness = local process health only; readiness may include dependencies.
3. (a) Node isn't PID 1 (started via `npm start`), so SIGTERM never reached it — use exec-form `CMD ["node", "server.js"]`. (b) Keep-alive connections held open prevent `server.close()` from completing — call `server.closeIdleConnections()` and keep a bounded force-exit timeout as backstop.
4. A timeout means you don't know whether the first attempt succeeded, so a retry can double-charge. Fix: client sends an idempotency key (UUID); the server stores it and returns the cached result on replay, making the retry safe.
5. `JSON.parse` creates an ordinary own property named `__proto__`. Pollution happens when a deep-merge/clone utility later walks the object and assigns through the prototype chain. Defend by stripping `__proto__`/`constructor`/`prototype` at schema validation and using `Object.create(null)` for untrusted-key maps.

</details>

## TL;DR

- Make Node PID 1 (`CMD ["node", "server.js"]`) or SIGTERM may never reach your process.
- On SIGTERM: readiness → false, `server.close()` + `closeIdleConnections()`, drain in-flight work under a bounded timeout, close pools, `exit(0)` — all inside the orchestrator's ~30 s grace window.
- Liveness = local process health only (failure restarts); readiness = fit for traffic, may check dependencies (failure just unroutes).
- Log JSON with a correlation ID propagated via `AsyncLocalStorage`; never log secrets or whole `req`/`res` objects.
- Config and secrets live in env vars, validated at startup with fail-fast; OpenTelemetry covers metrics/logs/traces at the boundaries.
- Validate every input at the edge with a schema library; parameterize SQL; guard against path traversal, prototype pollution, and ReDoS.
- Lock dependencies (`npm ci`, committed lockfile), run `npm audit` in CI on a schedule, ship prod images with `--omit=dev` and a non-root user on a pinned LTS base.
- Outbound calls: timeouts via AbortSignal on everything, exponential-backoff-with-jitter retries on idempotent ops only, circuit breakers to fail fast during outages.
- Uncaught exceptions: log, run the same graceful shutdown path, exit — never swallow and continue.
- Write the runbook before the 3 a.m. page: error-spike, latency, memory-leak, rollback, and secret-rotation procedures.
