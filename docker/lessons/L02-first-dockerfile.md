# Your First Dockerfile
> **From consumer to producer**: Author a Dockerfile, build your own image, and run it — seeing the build sequence firsthand.

**Tier:** Beginner  ·  **Lesson handle:** Write a Dockerfile that packages a small app, build it with a meaningful tag, run it, reach it from the host, change one source line, rebuild, and observe which steps re-run.

---

## Intuition

In L01 you consumed images — you pulled something off Docker Hub and ran it. That felt like buying a pre-made meal. Writing a Dockerfile is learning to cook: you specify ingredients, preparation steps, and the final shape of the dish, and Docker produces a repeatable, portable image from those instructions.

Think of a Dockerfile as a **recipe card**. Each instruction on the card ("add flour", "bake at 180°C for 30 minutes") corresponds to one line in your file. Docker follows the card top-to-bottom, exactly once, and at the end you have a finished image — the cooked dish — that you can serve (run as a container) as many times as you want without re-executing the recipe.

The critical insight to hold onto: **the Dockerfile is read at build time; the container lives at run time**. When you write `RUN npm install`, that command executes during the build. The resulting `node_modules` directory is baked into the image. By the time someone runs the container, `npm install` is ancient history — it already happened. This distinction between build-time and run-time shows up constantly in Docker and is worth internalizing early.

---

## What's Actually Happening

### The build process, step by step

When you run `docker build`, Docker:

1. Collects the **build context** — a snapshot of files it can read from (more on this in L04; for now, think "the directory you point it at").
2. Reads your Dockerfile top-to-bottom.
3. Executes each instruction as a separate step.
4. After each step, commits the filesystem state as a new read-only **layer**.
5. At the end, stacks all those layers into the final image and tags it with the name you provided.

Each layer is identified by a hash of its contents. If Docker has already seen a given layer (because the instruction and its inputs haven't changed), it reuses the cached result rather than re-running that step. This is the **build cache**, and it's why the second build is almost always faster than the first. You'll exploit this deliberately in L03; for now, just notice it happening.

### Core instructions and what they do

**`FROM <image>[:<tag>]`**  
Every Dockerfile starts here. This declares the **base image** — the starting filesystem your subsequent steps will modify. `FROM python:3.12-slim` means "begin with a minimal Debian image that already has Python 3.12 installed." Without `FROM`, you have nowhere to start. Docker reads this first and pulls the base image if it isn't already local.

**`WORKDIR /some/path`**  
Sets the current working directory inside the image for all subsequent `RUN`, `COPY`, `ADD`, `CMD`, and `ENTRYPOINT` instructions. If the path doesn't exist, Docker creates it. Think of it as `cd` + `mkdir -p` combined. Prefer this over sprinkling `cd` inside `RUN` commands — it's explicit and the intent is clear.

**`COPY <src> <dest>`**  
Copies files from the build context (your local machine) into the image filesystem. `COPY app.py .` copies `app.py` from the build context root into `WORKDIR`. This is a build-time transfer — changes you make to `app.py` after the build are invisible to the container until you rebuild.

**`RUN <command>`**  
Executes a shell command during the build. The result (new files, installed packages, compiled binaries) is captured in a new layer. Common uses: `RUN pip install -r requirements.txt`, `RUN apt-get update && apt-get install -y curl`. Each `RUN` is one layer; you'll learn to chain commands with `&&` in L03 for this reason.

**`ENV KEY=value`**  
Sets an environment variable that is available both during subsequent build steps and at container runtime. Good for things like `ENV PORT=8080` or `ENV PYTHONDONTWRITEBYTECODE=1`. Avoid using `ENV` for secrets — they end up baked into the image and are visible to anyone who inspects it.

**`EXPOSE <port>`**  
Documents which port the container's process will listen on. This is **metadata only** — it doesn't actually open or publish the port. Think of it as a comment that tools and operators can read. The actual port publishing happens at `docker run` time with `-p`.

**`CMD ["executable", "arg1", "arg2"]`**  
Specifies the default command to run when a container starts from this image. Only the last `CMD` in a Dockerfile takes effect. This is the **run-time entry point** — Docker doesn't execute it during the build at all. The array form (called exec form) is preferred because it avoids wrapping the command in a shell, giving you cleaner signal handling (crucial in L09).

### Tags and the implicit `latest`

When you build with `docker build -t myapp:1.0 .`, you are assigning the **name** `myapp` and the **tag** `1.0` to the resulting image. Tags are just mutable labels — aliases for an image ID.

If you omit the tag — `docker build -t myapp .` — Docker automatically applies the tag `latest`. This is a convention, not a guarantee of recency. An image tagged `latest` is simply whatever was most recently built and tagged that way. Many teams avoid relying on `latest` in production for exactly this reason, but for local exploration it's fine.

You can apply multiple tags to the same image after the fact with `docker tag`.

---

## The Workflow (copy this)

This is the loop you will repeat hundreds of times as a Docker practitioner. Follow it in order right now.

**Step 1 — Create a project directory**

```
mkdir hello-docker
cd hello-docker
```

**Step 2 — Write the app**

Create `app.py`:

```python
# app.py
from http.server import HTTPServer, BaseHTTPRequestHandler

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello from inside a container!\n")

    def log_message(self, format, *args):
        pass  # silence request logs for clarity

if __name__ == "__main__":
    server = HTTPServer(("0.0.0.0", 8080), Handler)
    print("Listening on port 8080")
    server.serve_forever()
```

This is the smallest possible HTTP server in Python's standard library — no dependencies beyond Python itself.

**Step 3 — Write the Dockerfile**

Create `Dockerfile` (no extension) in the same directory:

```dockerfile
# Start from an official, minimal Python image.
# "slim" variants strip documentation and unnecessary packages.
FROM python:3.12-slim

# All subsequent commands run from /app inside the image.
WORKDIR /app

# Copy our single source file into /app.
COPY app.py .

# Document that the server listens on 8080.
EXPOSE 8080

# When a container starts, run this command.
CMD ["python", "app.py"]
```

**Step 4 — Build the image**

```
docker build -t hello-docker:v1 .
```

Read the output carefully. You will see something like:

```
[+] Building 3.2s (7/7) FINISHED
 => [internal] load build definition from Dockerfile          0.0s
 => [internal] load build context                             0.0s
 => [1/3] FROM python:3.12-slim                               2.1s
 => [2/3] WORKDIR /app                                        0.0s
 => [3/3] COPY app.py .                                       0.0s
 => exporting to image                                        0.1s
 => => naming to docker.io/library/hello-docker:v1
```

Each bracketed `[N/N]` line is one build step. The numbers after the step name are how long it took. `FROM` dominates because it had to pull the base image.

**Step 5 — Verify the image exists**

```
docker images hello-docker
```

You should see `hello-docker` with tag `v1` and a size in the tens of megabytes.

**Step 6 — Run it**

```
docker run --rm -p 8080:8080 hello-docker:v1
```

- `--rm` removes the container automatically when it stops (keeps your environment clean while experimenting).
- `-p 8080:8080` maps port 8080 on your host to port 8080 inside the container. Format is `host:container`.

You should see `Listening on port 8080` printed.

**Step 7 — Reach it from the host**

In a second terminal (or a browser):

```
curl http://localhost:8080
```

Expected response:

```
Hello from inside a container!
```

You just hit a process running inside a container from your host machine. Port publishing is the bridge.

**Step 8 — Stop the container**

Back in the first terminal, press `Ctrl+C`. Because you used `--rm`, the container is automatically deleted.

**Step 9 — Change the source, rebuild, observe**

Edit `app.py`. Change the response body:

```python
self.wfile.write(b"Hello from v2 of my container!\n")
```

Now rebuild with a new tag:

```
docker build -t hello-docker:v2 .
```

Watch the output:

```
[+] Building 0.4s (7/7) FINISHED
 => [internal] load build definition from Dockerfile          0.0s
 => [internal] load build context                             0.0s
 => [1/3] FROM python:3.12-slim                    CACHED     0.0s
 => [2/3] WORKDIR /app                             CACHED     0.0s
 => [3/3] COPY app.py .                                       0.0s
 => exporting to image                                        0.1s
```

Notice `CACHED` next to steps 1 and 2. Docker didn't re-pull the base image or recreate `/app` — it reused what it already had. Only `COPY app.py .` actually re-ran, because `app.py` changed. The total build time dropped from ~3 seconds to ~0.4 seconds.

This is the cache at work. You'll learn to control it deliberately in L03.

**Step 10 — Run v2 and confirm**

```
docker run --rm -p 8080:8080 hello-docker:v2
```

```
curl http://localhost:8080
# Hello from v2 of my container!
```

v1 still exists untouched. You now have two versioned images.

---

## Produce the Artifact

Here is the complete, annotated Dockerfile for this lesson. Copy it, understand each line, then modify it for your own project.

```dockerfile
# ── Base ─────────────────────────────────────────────────────────────────────
# FROM sets the starting filesystem. Always be explicit about the tag —
# "python:3.12-slim" is more reproducible than "python:latest".
FROM python:3.12-slim

# ── Working directory ─────────────────────────────────────────────────────────
# WORKDIR creates the directory if it doesn't exist and cd's into it for all
# subsequent instructions. /app is a common convention for application code.
WORKDIR /app

# ── Source code ───────────────────────────────────────────────────────────────
# COPY <build-context-source> <image-destination>
# The trailing dot means "current WORKDIR" (/app).
COPY app.py .

# ── Environment ───────────────────────────────────────────────────────────────
# Optional: set runtime environment variables.
# ENV PORT=8080

# ── Documentation ─────────────────────────────────────────────────────────────
# EXPOSE tells operators (and tooling) which port the process listens on.
# It does NOT publish or open the port. That's -p at `docker run` time.
EXPOSE 8080

# ── Default command ───────────────────────────────────────────────────────────
# CMD runs when a container starts. Exec form (JSON array) is preferred.
# This does NOT run during the build.
CMD ["python", "app.py"]
```

And the companion app, complete and self-contained:

```python
# app.py — a zero-dependency HTTP server using Python's standard library
from http.server import HTTPServer, BaseHTTPRequestHandler
import os

PORT = int(os.environ.get("PORT", 8080))

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = b"Hello from inside a container!\n"
        self.send_response(200)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, format, *args):
        pass

if __name__ == "__main__":
    server = HTTPServer(("0.0.0.0", PORT), Handler)
    print(f"Listening on port {PORT}")
    server.serve_forever()
```

The `PORT` environment variable lets you override the port at runtime without modifying the source — a small taste of the flexibility containers enable.

---

## Pitfalls

### Pitfall 1: Using `FROM python:latest` (or any bare `latest`)

**What happens:** Your build is non-reproducible. Next week `python:latest` might pull a different Python minor version, silently breaking your app or its dependencies.

**The fix:** Always pin to a specific tag: `FROM python:3.12-slim`. You control when you upgrade, and the tag documents your intent.

---

### Pitfall 2: Forgetting `-p` and wondering why `localhost` doesn't respond

**What happens:** You run `docker run hello-docker:v1` without `-p 8080:8080` and then `curl localhost:8080` hangs or refuses. The container's port is not exposed to your host by default.

**The fix:** Remember that `EXPOSE` is documentation; `-p` is the actual bridge. `docker run -p 8080:8080 hello-docker:v1`.

If you want to find out which ports a running container has published:
```
docker ps
```
The `PORTS` column will show you exactly what's mapped.

---

### Pitfall 3: Running as root inside the container

**What happens:** By default, the process inside the container runs as root. This is a security concern — if the process is compromised, it has root access within the container's filesystem. (L06 covers this in depth.)

**The fix for now:** Be aware of it. For the purposes of this lesson, it's fine. You'll add `USER` later.

---

### Pitfall 4: Placing `CMD` in shell form instead of exec form

Shell form: `CMD python app.py`  
Exec form: `CMD ["python", "app.py"]`

**What happens with shell form:** Docker wraps the command in `/bin/sh -c "python app.py"`. Your Python process becomes a *child* of the shell, not PID 1. When the container receives a stop signal (SIGTERM), the shell may or may not forward it to Python, causing slow or messy shutdowns.

**The fix:** Always use exec form (the JSON array) for `CMD` and `ENTRYPOINT`. It's a small habit that pays dividends in L09 when you care deeply about graceful shutdown.

---

### Pitfall 5: `COPY`ing everything with `COPY . .` and accidentally including secrets

**What happens:** `COPY . .` copies your entire build context into the image — including `.env`, credential files, `__pycache__`, `.git`, and anything else that lives in the directory. Secrets can end up baked into the image and become readable by anyone with image access.

**The fix for now:** Be explicit — `COPY app.py .` rather than `COPY . .`. L04 goes deep on `.dockerignore` as the systematic solution.

---

### Pitfall 6: Expecting the container to pick up source changes without a rebuild

**What happens:** You edit `app.py`, run the existing container again, and expect the change to be reflected. It isn't. The source was baked in at build time.

**The fix:** Rebuild the image after every source change. In development you can avoid this with **bind mounts** (`-v $(pwd):/app`) which overlay your local directory into the container at runtime — but that's a runtime workaround, not the production model. The production model is always: change → rebuild → redeploy.

---

### Pitfall 7: Not reading the build output

**What happens:** Beginners often ignore the step-by-step output and lose the most immediate feedback tool they have. The output tells you exactly which steps ran, which were cached, and where a failure occurred.

**The fix:** Read every line at first. Notice which steps say `CACHED`. When something fails, the error appears inline at the step that failed. This output is your primary debugger for build issues.

---

### Pitfall 8: Naming the Dockerfile something other than `Dockerfile`

**What happens:** Docker looks for a file literally named `Dockerfile` (capital D, no extension) in the build context root. If you name it `dockerfile` (lowercase) or `Dockerfile.txt`, the build command won't find it without an explicit `-f` flag.

**The fix:** Stick with the conventional name `Dockerfile`. If you need multiple Dockerfiles in the same project (for different environments or stages), use `-f Dockerfile.prod` or `-f Dockerfile.dev` to specify which one.

---

## Terms Used

**Dockerfile**  
A plain-text recipe file containing a sequence of instructions Docker follows to build an image. Conventionally named `Dockerfile` with no extension.

**`FROM`**  
The first instruction in any Dockerfile. Declares the base image — the starting filesystem on top of which subsequent instructions operate.

**Base image**  
The image named in `FROM`. Often an official image from Docker Hub (e.g., `python:3.12-slim`, `node:20-alpine`, `ubuntu:22.04`). Provides the OS utilities and runtime your app needs.

**`WORKDIR`**  
Sets the working directory inside the image for subsequent instructions. Equivalent to `mkdir -p && cd` but declarative and tracked as a layer.

**`COPY`**  
Transfers files from the build context (your host machine) into the image filesystem at the specified path.

**`RUN`**  
Executes a shell command at build time and captures the resulting filesystem state as a new image layer.

**`ENV`**  
Sets an environment variable available both during subsequent build steps and at container runtime.

**`EXPOSE`**  
Metadata instruction documenting which port the container's process intends to listen on. Does not publish or open the port.

**`CMD`**  
Specifies the default command to execute when a container starts. Runs at container start time, not during the build. Only the last `CMD` in a Dockerfile is used.

**Exec form**  
The JSON array syntax for `CMD` and `ENTRYPOINT`: `["executable", "arg1", "arg2"]`. Runs the command directly without a shell wrapper, ensuring cleaner signal delivery.

**Shell form**  
The plain-string syntax for `CMD` and `RUN`: `CMD python app.py`. Wraps the command in `/bin/sh -c`. Convenient but has signal-delivery drawbacks for `CMD`/`ENTRYPOINT`.

**Build context**  
The set of files Docker can access during the build — typically the directory you pass to `docker build`. Anything outside this directory is invisible to `COPY`.

**Build cache**  
Docker's mechanism for reusing the result of a previous step when its instruction and inputs haven't changed. Makes subsequent builds much faster. Explored fully in L03.

**Tag**  
A mutable human-readable label attached to an image. Format: `name:tag` (e.g., `hello-docker:v1`). If the tag is omitted, Docker defaults to `latest`.

**`latest` tag**  
The implicit tag applied when no tag is specified. It means "whatever was most recently built and tagged this way" — not necessarily the newest or most stable version.

**Port publishing (`-p`)**  
The `docker run` flag that maps a host port to a container port, making the container's network service reachable from outside. Format: `-p <host-port>:<container-port>`.

**Build time vs. run time**  
Build time: when `docker build` executes. `FROM`, `RUN`, `COPY`, `WORKDIR`, `ENV`, `EXPOSE` all act here. Run time: when `docker run` starts a container. `CMD` and `ENTRYPOINT` execute here. This distinction is fundamental to understanding Docker's model.

---

## Going Deeper

You can now produce an image from scratch and run it reliably. The next question is: *how do I make it fast?*

Right now your build takes a few seconds. For a real app — one with dozens of dependencies, compiled assets, or a full `pip install` — it can take minutes. The difference between a slow build and a fast one almost always comes down to **layer ordering and the build cache**.

In **L03 — Layers and the Build Cache**, you will learn:

- Why the order of your `COPY` and `RUN` instructions determines whether the cache helps or hurts you.
- Why `COPY requirements.txt .` followed by `RUN pip install` should come *before* `COPY . .` — not after.
- The difference between `ENTRYPOINT` and `CMD` and when to combine them.
- Why `RUN apt-get update && apt-get install -y ...` should always be a single instruction.

The bridge: in this lesson you watched `FROM` and `WORKDIR` say `CACHED` on your second build while `COPY app.py .` re-ran. In L03, you learn to design your Dockerfile so that the *expensive* steps are the ones that cache, and the *cheap* steps are the ones that re-run — turning rebuild discipline into a first-class engineering practice.
