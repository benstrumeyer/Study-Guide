# Layers and the Build Cache
> **Order matters**: placing stable instructions before volatile ones turns slow rebuilds into near-instant ones.

**Tier:** Novice  ·  **Lesson handle:** Reorder a Dockerfile so that dependency installation is cached independently of source changes, then prove it: time a rebuild after a source-only edit and show that the dependency-install layer was reused from cache.

---

## Intuition

Picture a stack of transparent acetate sheets — the kind teachers used with overhead projectors. Each sheet adds something to the image beneath it. If you want to change what's on sheet five, you pull it out and replace it, but sheets one through four remain exactly as they were. You slide the new sheet in and you're done.

That is almost exactly how Docker layers work.

When Docker builds an image from a Dockerfile, every instruction (`FROM`, `RUN`, `COPY`, `ENV`, etc.) produces one new acetate sheet — one layer — stacked on top of all the previous ones. Once a layer has been built, Docker stores it by a content hash. If the instruction and everything that feeds into it are identical on the next build, Docker doesn't re-execute anything — it just reuses the cached sheet. If something changes, that sheet gets replaced, and every sheet above it gets replaced too, because they were built on top of a now-different foundation.

This has one enormous practical implication: **things that change rarely should go near the bottom of the stack; things that change often should go near the top.**

In almost every application, the dependency manifest (`package.json`, `requirements.txt`, `go.mod`, `pom.xml`, …) changes far less often than the source code. Yet in a naive Dockerfile, developers routinely write:

```dockerfile
COPY . .
RUN npm install
```

This means every time you edit a single line of source code, the `COPY . .` layer changes, which busts the cache for `RUN npm install`, which re-downloads the entire internet. Flip those two concerns — copy the manifest first, install, then copy source — and dependency installation is cached across every source-only edit. On a project with hundreds of dependencies, this is the difference between a 90-second rebuild and a 3-second one.

---

## What's actually happening

### The union filesystem

Docker images are built on a **union filesystem** (OverlayFS on most modern Linux hosts). A union filesystem presents multiple read-only directory trees as a single merged view. Each layer is a read-only directory tree that records only the files that changed relative to the layer below it. At runtime, Docker adds one more writable layer on top — the container's ephemeral scratch space from L01 — and the union filesystem merges everything into a coherent root.

Because each layer stores only a diff, two images that share a common base (same `FROM` line, same early instructions) share those layers on disk. Your host might have dozens of images that all share the same OS base layer, paying for it in disk space only once.

### Content-addressed caching

Docker identifies each layer by a **content hash** of:

1. The Dockerfile instruction text itself.
2. For `COPY` and `ADD`, the contents of the files being copied (checksummed from the build context).
3. The hash of the layer immediately below it.

Because the hash chains down from the base, any change at layer N invalidates the cached hash for every layer from N onward. This is not a bug — it is the only correct behavior for a content-addressed system. If you change layer 3, layer 4 was built on top of layer 3, so layer 4's hash is now meaningless.

### The build cache in practice

When you run `docker build`, the daemon walks through each instruction in order. For each instruction it computes the expected cache key and asks: "Do I already have a layer with this key?" If yes, it prints `---> Using cache` and moves on. If no (a **cache miss**), it executes the instruction, stores the resulting layer, and marks all subsequent instructions as cache misses automatically — no further lookups are attempted for the rest of the build, because their hashes are now guaranteed to differ.

This "once busted, always busted for the remainder" rule is why instruction order is so consequential.

```mermaid
flowchart TD
    A["Builder reaches next instruction"] --> B{"Cache key matches a stored layer?"}
    B -->|"yes"| C["Reuse cached layer <br/> (prints 'Using cache')"]
    B -->|"no - cache miss"| D["Execute instruction, store new layer"]
    C --> E["Move to next instruction"]
    D --> F["Mark every remaining instruction as a cache miss"]
    F --> E
```

*Once an instruction misses the cache, every instruction after it misses too — no further lookups are attempted.*

### What invalidates the cache for COPY

For `COPY` instructions specifically, Docker checks the contents of every file and directory being copied. It does not look at timestamps — it checksums the actual bytes. If you `touch` a file without changing its contents, the layer is still a hit. If you add one character to your `src/index.js`, the layer is a miss.

This is also why `.dockerignore` matters here (covered in depth in L04): if your build context contains files that change on every build — a local log file, a compiled artifact, a `.git` directory — those files will bust the cache for any `COPY . .` instruction that runs after them, even if you never intentionally modified application code.

### CMD vs ENTRYPOINT — and exec vs shell form

These two instructions define what runs when `docker run` is executed on your image. They interact in ways that trip up almost everyone the first time.

**ENTRYPOINT** defines the executable. It is the thing the container *is*. If your container is a web server, the ENTRYPOINT is the web server binary.

**CMD** defines the default arguments. If you provide arguments to `docker run`, they replace CMD entirely but leave ENTRYPOINT alone.

So these three are very different:

```dockerfile
# 1. Only CMD — the whole command is replaceable
CMD ["node", "server.js"]

# 2. Only ENTRYPOINT — hard-wired executable, no default args
ENTRYPOINT ["node"]

# 3. Both — executable is fixed, default args are overridable
ENTRYPOINT ["node"]
CMD ["server.js"]
```

With option 3, running `docker run myimage debug.js` will execute `node debug.js` — the ENTRYPOINT is preserved, only the CMD argument was replaced.

**Exec form vs shell form** is the other half of this. Every `RUN`, `CMD`, and `ENTRYPOINT` instruction can be written in one of two forms:

```dockerfile
# Shell form — string, runs via /bin/sh -c
CMD node server.js

# Exec form — JSON array, runs directly without a shell
CMD ["node", "server.js"]
```

Shell form spawns `/bin/sh -c` as the process, and your actual command becomes a child of that shell. This matters critically for **signal handling**: when Docker sends `SIGTERM` to ask the container to shut down, it sends the signal to PID 1 — the shell. The shell may or may not forward the signal to the child process. Many shells do not. Your application never gets the shutdown signal and Docker force-kills it after a timeout.

Exec form bypasses the shell entirely. Your process *is* PID 1. It receives `SIGTERM` directly. This is covered in depth in L09, but the rule to internalize now is:

> **Always use exec form for ENTRYPOINT and CMD.** Shell form is convenient for RUN instructions (where signal handling doesn't matter), but it is a trap for ENTRYPOINT and CMD.

There is one additional practical difference: shell form processes environment variable interpolation via the shell (`$HOME`, `${PORT}`, etc.). Exec form does not — you get the literal string `$PORT` if that's what you write. If you need variable expansion in exec form, you have to be explicit: `CMD ["/bin/sh", "-c", "node server.js --port $PORT"]` — but at that point you've reintroduced the shell, so think carefully about whether you actually need it.

---

## The workflow (copy this)

This workflow builds a simple Node.js app, demonstrates the cache-busted naive Dockerfile, then fixes it and proves the improvement.

**1. Create a minimal app**

```
myapp/
  package.json
  package-lock.json
  src/
    index.js
```

`package.json`:
```json
{
  "name": "myapp",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.18.0"
  }
}
```

`src/index.js`:
```javascript
const express = require('express');
const app = express();
app.get('/', (req, res) => res.send('Hello from Docker'));
app.listen(3000, () => console.log('Running on port 3000'));
```

**2. Write the naive Dockerfile (BAD — do not ship this)**

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "src/index.js"]
```

**3. Time the first build (cold cache)**

```bash
time docker build -t myapp:naive .
```

Note the total time. On a project with real dependencies this will be dominated by `npm install`.

**4. Edit a source file and rebuild**

```bash
echo "// changed" >> src/index.js
time docker build -t myapp:naive .
```

Watch the output. You will see every step execute — no `Using cache` anywhere after the `COPY . .` line. The full `npm install` runs again.

**5. Rewrite the Dockerfile (GOOD)**

```dockerfile
FROM node:20-alpine
WORKDIR /app

# Copy only the dependency manifest first
COPY package.json package-lock.json ./

# Install dependencies — this layer is cached as long as the manifests don't change
RUN npm ci

# Now copy source — changes here do NOT bust the npm ci layer
COPY src/ ./src/

ENTRYPOINT ["node"]
CMD ["src/index.js"]
```

Key changes from the naive version:
- `COPY package.json package-lock.json ./` isolates the manifest as its own layer.
- `RUN npm ci` (preferred over `npm install` in CI/CD — uses the lockfile, fails if lockfile is out of date) is now cached independently.
- `COPY src/ ./src/` copies only source, and sits above the install layer.
- `ENTRYPOINT` + `CMD` in exec form replaces the single `CMD`.

**6. Build cold, then prove the cache**

```bash
# First build — everything runs
time docker build -t myapp:good .

# Edit source only
echo "// changed again" >> src/index.js

# Rebuild — watch for "Using cache" on the npm ci step
time docker build -t myapp:good .
```

You should see output like:

```
 => CACHED [2/5] COPY package.json package-lock.json ./     0.0s
 => CACHED [3/5] RUN npm ci                                  0.0s
 => [4/5] COPY src/ ./src/                                   0.1s
```

The `npm ci` step shows `CACHED`. The total rebuild time collapses to a few seconds regardless of how large `node_modules` is.

**7. Verify the container runs correctly**

```bash
docker run --rm -p 3000:3000 myapp:good
curl http://localhost:3000
```

**8. Inspect the layers**

```bash
docker history myapp:good
```

This shows each layer, its size, and the instruction that created it. Note how the `npm ci` layer is large (it contains `node_modules`) while the `COPY src/` layer is small.

---

## Produce the artifact

Here is the complete optimized Dockerfile template. Fill in the language-specific sections for your project.

```dockerfile
# ── Base ──────────────────────────────────────────────────────────────────────
FROM node:20-alpine
# For Python: FROM python:3.12-slim
# For Go: FROM golang:1.22-alpine (but see L05 for multi-stage)

WORKDIR /app

# ── Dependencies (cached layer) ───────────────────────────────────────────────
# Copy ONLY the manifest files first — not your source.
# This layer is invalidated only when these files change.
COPY package.json package-lock.json ./
# Python equivalent: COPY requirements.txt ./
# Go equivalent: COPY go.mod go.sum ./

RUN npm ci
# Python: RUN pip install --no-cache-dir -r requirements.txt
# Go: RUN go mod download

# ── Source (volatile layer) ───────────────────────────────────────────────────
# Copy source after installing dependencies.
# Edits to source only bust this layer and anything above it.
COPY src/ ./src/

# ── Runtime ───────────────────────────────────────────────────────────────────
# ENTRYPOINT: the executable — fixed, not replaceable by docker run args
# CMD: default arguments — replaceable by docker run args
# Both in exec form (JSON array) so your process is PID 1 and receives signals.
ENTRYPOINT ["node"]
CMD ["src/index.js"]
```

The pattern generalizes to any language:

| Language | Manifest files | Install command |
|----------|---------------|----------------|
| Node.js  | `package.json`, `package-lock.json` | `npm ci` |
| Python   | `requirements.txt` | `pip install -r requirements.txt` |
| Python (Poetry) | `pyproject.toml`, `poetry.lock` | `poetry install --no-dev` |
| Go       | `go.mod`, `go.sum` | `go mod download` |
| Ruby     | `Gemfile`, `Gemfile.lock` | `bundle install` |
| Java (Maven) | `pom.xml` | `mvn dependency:go-offline` |
| Rust     | `Cargo.toml`, `Cargo.lock` | `cargo fetch` |

---

## Pitfalls

### Pitfall 1: Copying everything before installing dependencies

```dockerfile
# BAD
COPY . .
RUN npm install
```

**The problem:** Any file change in the entire project — including files that have nothing to do with dependencies — will bust the `npm install` cache.

**The fix:** Always separate manifest copy from source copy.

```dockerfile
# GOOD
COPY package.json package-lock.json ./
RUN npm install
COPY . .
```

---

### Pitfall 2: Using shell form for ENTRYPOINT

```dockerfile
# BAD
ENTRYPOINT node src/index.js
```

**The problem:** This runs as `/bin/sh -c "node src/index.js"`. The shell becomes PID 1. When Docker sends `SIGTERM`, the shell may absorb it without forwarding to `node`. Your app gets force-killed after the stop timeout, potentially corrupting state or dropping in-flight requests.

**The fix:**

```dockerfile
# GOOD
ENTRYPOINT ["node", "src/index.js"]
```

Or split ENTRYPOINT/CMD:

```dockerfile
ENTRYPOINT ["node"]
CMD ["src/index.js"]
```

---

### Pitfall 3: Putting ENV after COPY

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY . .
ENV NODE_ENV=production   # BAD position
RUN npm ci
```

**The problem:** ENV instructions create layers. If ENV comes after COPY, changing the ENV value busts the COPY layer (and the install). More subtly, some tools inspect ENV during installation — they need to see it before the install runs.

**The fix:** Place ENV instructions before the instructions they influence.

```dockerfile
FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production   # GOOD position — before install
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
```

---

### Pitfall 4: Treating CMD as immutable

```dockerfile
CMD ["node", "src/index.js"]
```

Developers sometimes expect this to always run. But `CMD` is just a default. Running `docker run myapp bash` will give you a shell instead. If your ENTRYPOINT is the thing that must always run, put it in ENTRYPOINT and use CMD only for default arguments.

**The fix:** Understand the contract. Use ENTRYPOINT for the executable, CMD for overridable arguments.

---

### Pitfall 5: Forgetting that RUN commands chain state in a single layer

```dockerfile
# These are THREE layers
RUN apt-get update
RUN apt-get install -y curl
RUN rm -rf /var/lib/apt/lists/*
```

**The problem:** The `rm` runs in a different layer than `apt-get install`. The package cache files are written to the install layer and never actually removed from the image — the remove layer just adds a tombstone that hides them from the union filesystem view, but the bytes are still in the lower layer, bloating the image.

**The fix:** Chain related commands in a single RUN instruction so all side effects happen in one layer.

```dockerfile
# ONE layer — the cache is never persisted
RUN apt-get update && \
    apt-get install -y curl && \
    rm -rf /var/lib/apt/lists/*
```

---

### Pitfall 6: Cache hits on a stale lockfile

You edit `package.json` to add a dependency but forget to run `npm install` locally to update `package-lock.json`. The build sees a changed `package.json`, busts the cache correctly, and runs `npm ci` — but `npm ci` fails because the lockfile is out of sync.

**The fix:** `npm ci` is intentionally strict about this; it will error rather than silently install the wrong versions. Always commit both `package.json` and `package-lock.json` together. The same discipline applies to other lockfiles.

---

### Pitfall 7: Relying on `--no-cache` as a substitute for good ordering

```bash
docker build --no-cache -t myapp .
```

`--no-cache` disables the cache for the entire build. Some teams run this in CI "to be safe." It works, but it throws away the primary performance benefit of layers. Correct ordering means you only bust the layers that actually changed.

**The fix:** Fix the Dockerfile ordering. Reserve `--no-cache` for diagnosing cache correctness issues, not as a permanent CI flag.

---

### Pitfall 8: Mixing ENTRYPOINT and CMD forms

```dockerfile
ENTRYPOINT node          # shell form
CMD ["src/index.js"]     # exec form
```

**The problem:** When ENTRYPOINT is shell form, CMD is not appended as arguments — the shell form completely ignores CMD. The behavior is confusing and undocumented-feeling.

**The fix:** Use the same form for both. Exec form for both is the safe default.

```dockerfile
ENTRYPOINT ["node"]
CMD ["src/index.js"]
```

---

## Terms used

**Layer**
A read-only filesystem diff produced by a single Dockerfile instruction. Layers are stacked by the union filesystem to form the complete image view. Each layer stores only what changed relative to the layer below it.

**Union filesystem (OverlayFS)**
A filesystem driver that presents multiple read-only directory trees as a single merged view. Docker uses OverlayFS on most Linux hosts to stack image layers and add a writable container layer on top.

**Build cache**
Docker's mechanism for reusing previously computed layers. For each instruction, Docker derives a cache key from the instruction text, file contents (for COPY/ADD), and the parent layer's hash. A hit skips re-execution; a miss executes and marks all subsequent instructions as misses.

**Cache invalidation**
The process by which a layer's cache entry becomes unusable. Triggered when the instruction text changes, the files being copied change (for COPY/ADD), or any earlier layer was invalidated. Once busted, all layers above are also busted.

**Cache key**
The content hash Docker uses to look up a layer in the cache. For `RUN` instructions this is derived from the instruction string and the parent hash. For `COPY`/`ADD` it additionally includes checksums of the copied files.

**ENTRYPOINT**
The Dockerfile instruction that defines the executable run when a container starts. Not overridable by arguments passed to `docker run` (only replaceable with `--entrypoint`). Should use exec form.

**CMD**
The Dockerfile instruction that defines default arguments for the container. Completely replaced when arguments are passed to `docker run`. Works as default arguments to ENTRYPOINT when both are specified in exec form.

**Exec form**
JSON array syntax for RUN/CMD/ENTRYPOINT (e.g., `["node", "server.js"]`). The process is executed directly without a shell, making it PID 1 and ensuring it receives signals correctly.

**Shell form**
String syntax for RUN/CMD/ENTRYPOINT (e.g., `node server.js`). Wraps execution in `/bin/sh -c`. Convenient for RUN (allows shell features like pipes), but dangerous for ENTRYPOINT/CMD due to signal-handling implications.

**PID 1**
The first process in a Linux process tree. Has special responsibilities: it receives signals sent to the container, and it must reap zombie processes. In exec form, your application is PID 1. In shell form, the shell is PID 1.

**Content hash**
A cryptographic digest of file contents used by Docker's cache to determine whether files have changed. Unlike timestamps, content hashes are reliable across machines and clocks.

**`npm ci`**
The Node.js equivalent of "install exactly what the lockfile says." Faster than `npm install` for CI/CD because it does not resolve versions — it fails if `package-lock.json` is missing or inconsistent with `package.json`. Preferred over `npm install` in Dockerfiles.

**`docker history`**
A command that lists each layer of an image, the instruction that created it, its size, and when it was created. Essential for diagnosing image size and layer structure.

---

## Going deeper

You now have the core mental model for build performance: layers are cached by content hash, cache busts cascade downward, and instruction ordering is a first-class design decision. This is enough to make real-world builds dramatically faster.

Two natural extensions follow from here:

**The build context** is the directory Docker sends to the daemon when you run `docker build`. You have been `COPY`-ing files from it, but you may not have thought hard about what else is in it. If your build context includes large files, compiled artifacts, secrets, or a `.git` directory, those files land in the cache key calculation and slow down the context transfer on every build — even if you never `COPY` them. L04 addresses this directly: `.dockerignore` is to the build context what `.gitignore` is to version control, and `COPY` is the instruction you should always prefer over `ADD`.

**Multi-stage builds** are the next level up. Once you internalize layers and caching, multi-stage builds become the natural answer to: "Why is my image 800MB when my app is 10MB?" You build in one stage (with the compiler, test tools, dev dependencies), then copy only the compiled artifact into a minimal final stage that ships nothing but the runtime. That is L05.

> Next up — **L04: The Build Context and .dockerignore** — learn why what you *don't* copy into an image is just as important as what you do.
