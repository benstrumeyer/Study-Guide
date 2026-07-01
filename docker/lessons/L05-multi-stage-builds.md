# Multi-Stage Builds
> **Leave the toolchain behind**: build in a heavy stage, copy only the artifact into a lean final stage — and shrink your image by an order of magnitude.

**Tier:** Intermediate  ·  **Lesson handle:** Convert a single-stage image that ships its entire toolchain into a multi-stage build whose final image contains only the runtime and the compiled/bundled artifact — and show the resulting image-size drop.

---

## Intuition

Imagine you're baking a wedding cake. You need industrial mixers, specialty pans, a piping kit, a kitchen scale, bags of flour and sugar, and a half-dozen other tools just to make the thing. But the guest doesn't want the kitchen. They want the cake.

A single-stage Docker build is like wrapping up the entire kitchen along with the cake and shipping it to the wedding. The guest receives a 400-pound crate when all they needed was a three-tiered dessert.

Multi-stage builds let you use the kitchen fully, then carefully slide just the cake into a small, elegant box for delivery.

The "kitchen" in software terms is the compiler, the build system, the test runner, the Node.js development toolchain, the Go standard library sources, the Rust cargo cache — all the scaffolding required to transform source code into a runnable artifact. At runtime, none of that scaffolding executes. It just sits in the image, bloating every pull, every push, every vulnerability scan, and every layer that a downstream image inherits.

Multi-stage builds solve this with a simple observation: **a Dockerfile can have more than one `FROM` instruction**, and each `FROM` starts a fresh image. You can `COPY --from` a previous stage to pull files across — but none of the intermediate layers from that stage follow. Only the bytes you explicitly copy arrive in the final image.

---

## What's Actually Happening

### Multiple FROM Instructions

When Docker's builder encounters a second `FROM` statement, it does not continue the previous image. It starts a completely new base. Layers from the previous stage are retained in the build cache on the host, but they are not part of any image that gets tagged or pushed unless you explicitly `--target` that stage (more on that later).

A typical file looks like:

```dockerfile
FROM node:20 AS builder
# ... install deps, compile, bundle ...

FROM node:20-alpine AS runtime
# ... copy only the output from builder ...
```

The `AS <name>` clause is optional but strongly recommended. It gives the stage a stable name you can reference in `COPY --from` and `--target` flags. Without it, you reference stages by zero-based index (`--from=0`), which breaks silently if you insert a new stage above.

### COPY --from

The key instruction that moves artifacts between stages is:

```dockerfile
COPY --from=builder /app/dist ./dist
```

`--from` accepts either the stage name (`builder`) or its numeric index. When the builder resolves this, it reaches back into the layer cache for that named stage and extracts the specified path. Only those specific bytes land in the current stage's layer. The 800 MB of compiler toolchain that produced them stays behind.

`COPY --from` can also reference a completely external image — not just a stage in the same file:

```dockerfile
COPY --from=alpine:latest /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
```

This pulls TLS certificates from a public Alpine image into your runtime stage without making Alpine your base. Useful but easy to misuse — stick to named stages for your own build artifacts.

### What "leaving layers behind" really means

From L03 you know that every instruction in a Dockerfile adds a layer. When you start a new `FROM`, you start a fresh layer stack. The final image's layer graph contains only the layers built up from the last `FROM` (or the targeted `FROM`) — plus the base layers of that stage's base image.

The build cache on the host machine still holds the builder stage's layers, which is why incremental rebuilds are fast — Docker does not re-run `npm install` if the package files haven't changed. But when you push the tagged final image to a registry, only the runtime stage's layers travel over the wire.

### How BuildKit handles this

Modern Docker uses BuildKit as its default builder. BuildKit is smarter than the classic builder: it analyzes the dependency graph between stages and **only builds stages that are actually needed by the target**. If you have three stages but the final image only depends on stage two's output, stage three is never executed. This matters for complex Dockerfiles with many auxiliary stages (e.g., a test stage you run separately via `--target`).

BuildKit also parallelizes independent stages. If two stages share the same base but have no dependency on each other, BuildKit builds them concurrently. For large codebases with separate frontend and backend build stages this can meaningfully cut wall-clock build time.

---

## The Workflow (copy this)

Work through these steps in order. By the end you will have converted a bloated single-stage image to a lean multi-stage one and measured the difference.

### Step 1 — Establish a baseline with a single-stage build

Start with a Go application (Go is ideal for demonstrating this because the compiled binary is self-contained, making the contrast stark). Create the following files:

**`main.go`**
```go
package main

import (
    "fmt"
    "net/http"
)

func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "Hello from a lean container")
    })
    fmt.Println("Listening on :8080")
    http.ListenAndServe(":8080", nil)
}
```

**`go.mod`**
```
module example.com/hello

go 1.22
```

**`Dockerfile.single` (the before)**
```dockerfile
FROM golang:1.22

WORKDIR /app
COPY go.mod ./
COPY main.go ./

RUN go build -o server .

EXPOSE 8080
CMD ["./server"]
```

Build it and record the size:

```bash
docker build -f Dockerfile.single -t hello-single .
docker images hello-single
```

Note the size. On a standard `golang` base image this is typically several hundred megabytes — the full Go toolchain, the standard library sources, the build cache infrastructure — none of which your HTTP handler needs at runtime.

### Step 2 — Write the multi-stage Dockerfile

**`Dockerfile` (the after)**
```dockerfile
# ── Stage 1: Build ─────────────────────────────────────────────
FROM golang:1.22 AS builder

WORKDIR /app

# Copy dependency manifests first (cache-friendly, from L03)
COPY go.mod ./

# If you had external dependencies, run: RUN go mod download

# Copy source and compile
COPY main.go ./
RUN CGO_ENABLED=0 GOOS=linux go build -o server .

# ── Stage 2: Runtime ───────────────────────────────────────────
FROM scratch

# Copy only the compiled binary from the builder stage
COPY --from=builder /app/server /server

EXPOSE 8080
ENTRYPOINT ["/server"]
```

Two things to notice:

1. `FROM scratch` — this is Docker's empty base. Zero packages, zero shell, zero OS layers. The only thing in the final image is the binary itself (and anything else you explicitly `COPY` in).
2. `CGO_ENABLED=0` — disables cgo, producing a statically linked binary that has zero shared library dependencies. This is what makes `FROM scratch` viable for Go. Other languages require at least a minimal OS layer (see Pitfalls).

### Step 3 — Build and compare

```bash
docker build -t hello-multi .
docker images | grep hello
```

Compare the sizes side by side. For a trivial Go binary you will typically see the final image in the single-digit megabytes — sometimes under 10 MB versus several hundred MB for the single-stage version. The ratio depends on how much you compiled, but an order-of-magnitude reduction is common.

### Step 4 — Verify it runs

```bash
docker run --rm -p 8080:8080 hello-multi
curl http://localhost:8080
# Hello from a lean container
```

### Step 5 — Run a specific stage with --target

The builder stage is perfectly runnable and useful for debugging:

```bash
docker build --target builder -t hello-builder .
docker run --rm -it hello-builder bash
# Now you're inside the full Go environment, can inspect /app/server, run go test, etc.
```

`--target` tells Docker to stop building after the named stage and tag that intermediate image. Use this in CI to run tests inside the builder stage before promoting the final runtime image.

---

## Produce the Artifact

Here is a generalizable multi-stage template for three common language families. Study each, then adapt the one matching your project.

### Go — static binary into scratch

```dockerfile
FROM golang:1.22 AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -o /out/app .

FROM scratch
COPY --from=builder /out/app /app
ENTRYPOINT ["/app"]
```

Key flags:
- `-trimpath` removes local filesystem paths from the binary (good for reproducibility and not leaking your build machine's path structure)
- `go.mod` + `go.sum` copied first, `go mod download` run before source — maximizes layer cache reuse

### Node.js — build bundle, then copy to clean runtime

```dockerfile
FROM node:20 AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

FROM node:20 AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
COPY package.json ./
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

Three stages here: `deps` installs only production dependencies, `builder` installs everything and runs the build, `runtime` takes only the production node_modules and compiled output. The `devDependencies` (TypeScript, ESLint, test runners, bundler) never touch the final image.

### Python — compiled bytecode into a lean base

```dockerfile
FROM python:3.12 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --prefix=/install -r requirements.txt

FROM python:3.12-slim AS runtime
WORKDIR /app
COPY --from=builder /install /usr/local
COPY . .
EXPOSE 8000
CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

`pip install --prefix=/install` concentrates the packages into a single directory, making them easy to copy wholesale into the runtime stage. `python:3.12-slim` strips the compiler and build headers while retaining the Python interpreter.

---

## Pitfalls

### Forgetting that `FROM scratch` has no shell

`FROM scratch` contains nothing — no `sh`, no `bash`, no `ls`, no `/etc/passwd`. This means:

- You cannot use shell form `CMD ["sh", "-c", "..."]` — there is no shell to invoke
- You cannot `docker exec -it <container> bash` for debugging
- Any binary that calls `getpwuid()` or reads `/etc/passwd` at startup may crash

**Fix:** For Go, ensure `CGO_ENABLED=0` and that your binary does not need system calls dependent on libc. For everything else, use `FROM alpine` or `FROM distroless` (see L06) instead of `FROM scratch`.

### Copying the wrong files with COPY --from

A common mistake is copying a directory when you meant a file, or getting the path wrong:

```dockerfile
# Wrong: copies the entire /app directory tree, not just the binary
COPY --from=builder /app /

# Right: copies only the compiled output
COPY --from=builder /app/server /server
```

**Fix:** Be explicit with source paths. After building, inspect the builder stage interactively with `docker run --rm -it --entrypoint sh <builder-image>` (if it has a shell) or use `docker create` + `docker cp` to verify what's at the path you intend to copy.

### Shipping build secrets in an intermediate stage

Even though the final image does not contain the builder stage's layers, if you pass secrets as `ARG` or `ENV` in the builder stage and those values are sensitive, they remain in the build cache on the host and in any image you push with `--target builder`. The multi-stage boundary does not sanitize secrets baked into intermediate layers.

**Fix:** Use `RUN --mount=type=secret` (BuildKit secret mounts) to inject credentials at build time without writing them into any layer. Covered in L06.

### Breaking the cache by ordering COPY wrongly

This is a repeat of the L03 lesson but it bites especially hard in multi-stage builds where build times are already long. Copying all source files before installing dependencies means every source change invalidates the dependency install layer.

```dockerfile
# Bad: one source file change re-runs npm install
COPY . .
RUN npm ci

# Good: dependencies cached separately
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
```

**Fix:** Always copy manifests (package.json, go.mod, requirements.txt, Gemfile, pom.xml) first, install dependencies, then copy the rest of the source.

### Using `--from` with a stage index instead of a name

```dockerfile
# Fragile: stage 0 is the builder, until someone inserts a new stage above
COPY --from=0 /app/server /server
```

If you insert a new stage (say, a dedicated `deps` stage) above the builder, the index shifts and you silently copy from the wrong stage.

**Fix:** Always name your stages with `AS` and reference them by name.

### Assuming `--target` is only for debugging

`--target` is a first-class CI pattern. Many pipelines build `--target builder` to run the test suite inside the full dev environment, then build the final image (no `--target`) only if tests pass. The two `docker build` calls reuse the same layer cache, so you don't pay to re-run `npm install` or `go mod download` twice.

```bash
# CI pipeline
docker build --target builder -t myapp:test .
docker run --rm myapp:test npm test

# Only if tests pass:
docker build -t myapp:latest .
docker push myapp:latest
```

### Node.js: forgetting that `node_modules` must match the runtime OS

If you run `npm ci` in a Debian-based builder and copy `node_modules` to an Alpine runtime, native modules compiled against glibc will crash because Alpine uses musl. 

**Fix:** Make the builder and runtime base the same OS family. The simplest fix: use `node:20-alpine` as both the builder and runtime, or explicitly reinstall native modules in the runtime stage using `npm rebuild`.

---

## Terms Used

**Multi-stage build**
A Dockerfile that contains more than one `FROM` instruction. Each `FROM` starts a new stage with a fresh layer stack. Earlier stages exist as build-time scaffolding; only the final stage (or the `--target` stage) produces the tagged image.

**Stage**
The sequence of instructions starting at one `FROM` and ending immediately before the next `FROM` (or at the end of the file). Each stage has its own filesystem, its own layer history, and optionally a name assigned with `AS`.

**`AS <name>`**
The clause on a `FROM` instruction that assigns a human-readable name to a stage. Used in `COPY --from=<name>` and `docker build --target <name>`.

**`COPY --from`**
A variant of the `COPY` instruction that sources files from a named or indexed build stage (or an external image) rather than the build context. The primary mechanism for moving artifacts between stages.

**`--target`**
A flag to `docker build` that stops the build after a specified stage and tags that intermediate image. Used to run tests inside the builder environment or to produce debug images.

**`FROM scratch`**
Docker's empty base image — literally nothing. No OS, no shell, no libc. The smallest possible starting point for statically linked binaries.

**`CGO_ENABLED=0`**
A Go build environment variable that disables cgo, producing a statically linked binary with no shared library dependencies. Required for Go binaries that run in `FROM scratch`.

**`-trimpath`**
A Go compiler flag that strips local filesystem paths from the compiled binary. Improves reproducibility and avoids leaking the build host's directory structure.

**Static linking**
Compiling a binary such that all library code it depends on is bundled inside the binary itself, rather than resolved at runtime from the host OS's shared library files. Necessary for `FROM scratch` images.

**BuildKit**
Docker's modern, default build backend. Supports parallel stage execution, dependency-aware stage skipping, secret mounts, and cache mounts. Activated automatically in recent Docker versions.

**Distroless**
A family of minimal base images (from Google) that contain only the runtime (e.g., a JVM or the Python interpreter) with no shell, no package manager, and no other OS tooling. A middle ground between `FROM scratch` and a full OS image like Alpine. Covered in L06.

---

## Going Deeper

### What to study next

**Layer mechanics in the final image.** Run `docker history hello-multi` on your freshly built multi-stage image and compare it to `docker history hello-single`. Notice how dramatically the layer count and total size drops. Then run `docker inspect hello-multi` and look at the `RootFS.Layers` array — those are the cryptographic digests of every layer in the final image. This gives you a concrete mental map of what "leaving layers behind" actually means in the image manifest.

**BuildKit cache mounts.** Multi-stage builds help enormously, but the builder stage still re-downloads dependencies if the cache layer is cold (e.g., on a fresh CI runner). The next tool is `RUN --mount=type=cache`, which persists specific directories (like `~/.cache/go/pkg`, `node_modules/.cache`, or `~/.m2`) across builds without baking them into a layer. Combined with multi-stage builds, this makes even full rebuilds fast.

**Examining image contents without running.** `docker save hello-multi | tar -xO | tar -tv` lets you inspect the layer tarballs of any image without running it. For security and auditing this is invaluable — you can verify that the compiler binary does not appear in the final image's layers.

**Testing the `--target` pattern in a real CI pipeline.** Set up a GitHub Actions workflow (or any CI) where `docker build --target builder` runs your test suite, and `docker build` (no target) only runs if exit code is 0. This pattern — test inside the build environment, promote only on green — is one of the most reliable ways to enforce that your CI environment matches your production image.

### Bridge to L06

Multi-stage builds solve the *size* problem — you've evicted the toolchain. But the runtime base you land on still matters. `FROM ubuntu:22.04` as your runtime stage brings in hundreds of packages you don't need, each carrying its own CVE exposure. The next rung is about choosing a minimal, pinned base image, running your process as a non-root user, and making image scanning a mandatory gate in your build pipeline — so that what you ship is not just small, but hardened.
