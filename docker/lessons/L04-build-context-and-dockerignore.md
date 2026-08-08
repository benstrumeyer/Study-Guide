# The Build Context and .dockerignore
> **What you ship to the builder matters as much as what you put in the image**: the build context is an invisible performance and security surface that most developers ignore until it bites them.

**Tier:** Novice  ·  **Lesson handle:** Add a `.dockerignore` that excludes VCS metadata, local dependency folders, and secrets, then demonstrate the before/after difference in context size and confirm no excluded file landed in the final image.

---

## Intuition

Imagine you are moving to a new apartment. You hire a moving company and tell them your address. Before the truck even shows up, you have to make a decision: do you pack everything in the house — every drawer, every closet, the dead batteries in the junk drawer, your ex's mail from two years ago — or do you carefully pack only the things you actually need?

Most people moving to a new apartment pack only what they need. But most developers running `docker build` pack everything.

When you run `docker build .`, the dot is not just a hint about where to find the Dockerfile. It is an instruction to gather every file and directory rooted at that path and send the whole thing to the Docker daemon before a single instruction in the Dockerfile is executed. This bundle is called the **build context**. The daemon cannot see your filesystem; it can only see what you sent it. That bundle travels across a socket (or a network, if you are using a remote builder), and it lands in a temporary directory the builder uses as its working environment.

The context is not a stream that filters lazily as the Dockerfile runs. It is a full upfront transfer. Every megabyte of `node_modules`, every gigabyte of compiled output, every `.git` directory with its years of history, every `.env` file with your database password — all of it is transferred immediately, before the first `FROM` line runs.

The consequences are two-fold and they are easy to miss:

1. **Slow builds.** A context with a large `node_modules` or a `.git` folder can easily run to hundreds of megabytes or more. That transfer happens every single build, even when you changed one line of application code. On a CI machine with a cold cache and a modest connection to the daemon, this turns a 5-second logical change into a 60-second wall-clock wait, every time.

2. **Accidental secret leakage.** If your `.env`, `credentials.json`, AWS config in `~/.aws/`, or a private key ends up in the build context, and your Dockerfile contains even a single `COPY . .` instruction, those files are now baked into an image layer. They may not be in the final filesystem you think of as "the image," but they live in an intermediate layer. Anyone who pulls that image and inspects its history can extract them.

The `.dockerignore` file is the fix. It sits next to your Dockerfile and tells the builder which paths to exclude from the context bundle before the transfer begins. Getting it right is one of the highest-leverage, lowest-effort habits in Docker practice.

---

## What's actually happening

### The context transfer in detail

When you invoke `docker build [OPTIONS] PATH`, the Docker CLI reads the `PATH` argument, recursively walks the directory tree rooted there, applies any `.dockerignore` rules it finds, and streams the surviving files as a tar archive to the Docker daemon over the Unix socket at `/var/run/docker.sock` (or to a remote builder endpoint if you are using BuildKit's remote drivers). The daemon extracts the archive into a temporary directory. This extraction is complete before the daemon parses the Dockerfile.

That sequence matters: **the daemon cannot retroactively remove files from the context once they have been received.** Even if your Dockerfile never references a file, if it was in the context, it was transferred and stored. And if any `COPY` or `ADD` instruction is broad enough to pick it up, it will end up in a layer.

```mermaid
sequenceDiagram
    participant Dev
    participant CLI as Docker CLI
    participant Daemon as Docker Daemon
    Dev->>CLI: docker build .
    CLI->>CLI: read .dockerignore, walk directory tree
    CLI->>CLI: exclude ignored paths, tar the rest
    CLI->>Daemon: send build context archive
    Daemon->>Daemon: extract archive to temp directory
    Daemon->>Daemon: parse Dockerfile and run instructions
```

*Exclusion happens client-side, before the transfer — ignored files never reach the daemon at all.*

The CLI prints a line like:

```
Sending build context to Docker daemon  512.3MB
```

That line is the moment of the full transfer. If you see a number in the hundreds of megabytes, you have work to do.

### Where .dockerignore is read

The `.dockerignore` file must live in the **root of the build context** — the same directory you pass as `PATH` to `docker build`. The Docker CLI reads it before walking the directory tree, so excluded paths are never even included in the tar archive. They do not touch the daemon at all. This is why `.dockerignore` is a client-side filter: it reduces what is sent, not what is stored.

If you pass a different context root (e.g., `docker build -f ./infra/Dockerfile .`), the `.dockerignore` is still read from the context root (`.`), not from wherever the Dockerfile lives. Dockerfile path and context path are independent.

### .dockerignore syntax

The syntax is a line-by-line pattern list, similar to `.gitignore` but not identical:

- Blank lines and lines starting with `#` are ignored.
- A leading `!` negates (re-includes) a pattern: `!src/important.secret` would include that file even if `*.secret` excluded it.
- Patterns match paths relative to the context root.
- A pattern without a slash matches any file or directory by that name at any depth: `*.log` excludes every log file everywhere in the tree.
- A pattern with a slash is anchored or relative: `docs/*.md` excludes `.md` files inside `docs/` but not `docs/api/reference.md`.
- A leading `**/` matches any depth: `**/*.tmp` excludes all `.tmp` files at any nesting level.
- A trailing `/` means directory only: `build/` only excludes the `build` directory, not a file named `build`.

One important difference from `.gitignore`: the Dockerfile itself and the `.dockerignore` file are always sent to the daemon regardless of any patterns, because the daemon needs the Dockerfile to run the build. You cannot accidentally exclude your own Dockerfile.

### COPY vs ADD

Both instructions pull files from the build context into the image filesystem. They are not interchangeable.

**`COPY`** is explicit and predictable. It takes a source path (relative to the context root) and a destination path (inside the image), and it does exactly one thing: copies the files. No surprises.

**`ADD`** does everything `COPY` does, plus two extras that look like features but are mostly traps:

1. If the source is a URL, `ADD` will fetch and extract it. This introduces a network dependency at build time, makes the layer non-reproducible (the URL's content can change), and bypasses any caching your `.dockerignore` might provide. `RUN curl ... | tar ...` is more explicit and therefore better.
2. If the source is a local `.tar`, `.tar.gz`, `.tgz`, `.bz2`, or `.xz` file, `ADD` automatically extracts it at the destination. This is occasionally useful but more often surprising. If you just want the archive in the image without extracting it, `ADD` will silently do the wrong thing.

The Docker documentation itself recommends using `COPY` unless you specifically need `ADD`'s auto-extract behavior. Stick with `COPY` as your default. When you need to fetch a remote file, do it explicitly with `RUN wget` or `RUN curl`, so the intent is clear and the layer's behavior is easy to audit.

### How COPY paths are resolved

COPY sources are always resolved relative to the **context root**, not relative to your current shell directory, and not relative to the Dockerfile. This trips up people who have a project laid out like:

```
myproject/
  backend/
    src/
    Dockerfile       <- lives here
    package.json
  frontend/
    src/
```

If they run `docker build ./backend` from `myproject/`, the context root is `myproject/backend/`. Inside the Dockerfile, `COPY src/ /app/src/` means `myproject/backend/src/`, which is correct. But `COPY ../frontend/src/ /app/frontend/` will fail — you cannot escape the context root with `..`. The context is a sealed boundary.

If you need files from outside the Dockerfile's directory, you have two options: either move the build context root higher (run `docker build -f backend/Dockerfile .` from `myproject/`), or restructure the project so the Dockerfile's siblings contain everything it needs.

### BuildKit and the context

Modern Docker uses BuildKit as its default build backend. BuildKit is smarter about context transfer: it performs lazy context loading, meaning it only fetches the files that a given build instruction actually needs, rather than transferring everything upfront. This makes `.dockerignore` even more impactful, because it lets BuildKit skip large excluded directories entirely rather than downloading and discarding them.

Even with BuildKit, the `.dockerignore` behavior is preserved: excluded files are never available to any `COPY` or `ADD` instruction, regardless of the backend's optimization strategy. The security guarantee holds.

---

## The workflow (copy this)

The following steps walk through the full before/after cycle on a Node.js project. Adjust the language-specific folder names (e.g., `__pycache__`, `venv`, `target/`) for your stack.

**Step 1: Measure your current context size.**

From your project root, run:

```bash
# Dry-run: count what would be sent without actually building
docker build --no-cache --progress=plain . 2>&1 | grep "Sending build context"
```

Or, to avoid a real build entirely, simulate the tar without sending it:

```bash
tar -czh . | wc -c
```

This gives you a baseline in bytes. Note the number. On a greenfield Node.js project that has had `npm install` run locally, you will commonly see 50–300 MB just from `node_modules`.

**Step 2: Identify the bloat.**

List the largest directories and files in your project:

```bash
du -sh * .[^.]* 2>/dev/null | sort -rh | head -20
```

Common culprits:
- `node_modules/` (Node)
- `.git/` (any project)
- `venv/`, `.venv/` (Python)
- `target/` (Rust, Java Maven/Gradle)
- `dist/`, `build/`, `out/` (compiled output)
- `.env`, `.env.local`, `*.pem`, `*.key` (secrets)
- `coverage/`, `.nyc_output/` (test output)
- `*.log` files

**Step 3: Create or update your `.dockerignore`.**

In the project root (same directory as your Dockerfile), create `.dockerignore`:

```
# Version control
.git
.gitignore

# Local dependency directories — reinstalled inside the image
node_modules
.npm
.yarn

# Build output — rebuilt inside the image
dist
build
out

# Test artifacts
coverage
.nyc_output
*.lcov

# Secrets and local config — must never enter an image
.env
.env.*
*.pem
*.key
*.p12
.aws
.gcp

# Editor and OS noise
.DS_Store
.idea
.vscode
*.swp
*.swo
Thumbs.db

# Docker files themselves (no need to copy them into the image)
Dockerfile
Dockerfile.*
.dockerignore
```

**Step 4: Measure again.**

```bash
tar -czh . | wc -c
```

Compare to Step 1. A well-tuned `.dockerignore` on a Node.js project typically reduces the context from hundreds of megabytes to low single-digit megabytes. That is an order-of-magnitude reduction in transfer time, and it happens before a single Dockerfile instruction runs.

**Step 5: Rebuild and verify excluded files did not land in the image.**

Run a build:

```bash
docker build -t myapp:test .
```

Then inspect the image filesystem to confirm no excluded file is present:

```bash
# Open a shell in a temporary container
docker run --rm -it myapp:test sh

# Inside: check for artifacts that should be absent
ls /app/.git          # should not exist
ls /app/.env          # should not exist
ls /app/node_modules  # depends on your Dockerfile — may or may not be there
```

If your Dockerfile has `COPY . .` and those files are correctly absent from the image, your `.dockerignore` is working.

**Step 6: Audit your COPY instructions.**

Review your Dockerfile. Replace any `ADD` with `COPY` unless you have a specific reason for the former. Replace `COPY . .` with targeted copies where practical:

```dockerfile
# Less targeted — copies everything not ignored
COPY . .

# More targeted — explicit about intent, less likely to surprise you
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY src/ ./src/
```

Targeted `COPY` lines also interact well with build cache: if you change only `src/`, the `npm ci` layer is still cached (covered in L03).

---

## Produce the artifact

Here is a complete worked example: a Node.js Express API with a proper `.dockerignore` and Dockerfile.

**Project layout:**

```
my-api/
  src/
    index.js
    routes.js
  .env              <- local secrets, must not enter image
  .git/             <- git history, must not enter image
  node_modules/     <- local install, rebuilt inside image
  package.json
  package-lock.json
  Dockerfile
  .dockerignore
```

**`.dockerignore`:**

```
# VCS
.git
.gitignore
.gitattributes

# Local dependencies
node_modules
.npm

# Compiled output
dist
build

# Secrets
.env
.env.*
*.pem
*.key
*.p12
.aws

# Test artifacts
coverage
.nyc_output

# Editor and OS
.DS_Store
.idea
.vscode
*.swp

# Docker artifacts
Dockerfile
.dockerignore

# Logs
*.log
npm-debug.log*
```

**`Dockerfile`:**

```dockerfile
FROM node:lts-alpine

WORKDIR /app

# Copy dependency manifests first — maximizes cache reuse (see L03)
COPY package.json package-lock.json ./

# Install only production dependencies
RUN npm ci --omit=dev

# Copy application source — excluded files (node_modules, .env, .git)
# cannot land here because .dockerignore removed them from the context
COPY src/ ./src/

EXPOSE 3000
CMD ["node", "src/index.js"]
```

**Before `.dockerignore` — what `docker build .` sends:**

```
Sending build context to Docker daemon  187.4MB
```

**After `.dockerignore`:**

```
Sending build context to Docker daemon  42.6kB
```

That is approximately a 4,000x reduction in context size for a project whose actual source is only tens of kilobytes. The build that took 45 seconds to start (due to context transfer on a CI machine) now starts in under a second.

**Verification — confirm `.env` is not in the image:**

```bash
docker run --rm myapp:test sh -c "ls /app/.env 2>&1"
# Output: ls: /app/.env: No such file or directory
```

**Verification — confirm `.git` is not in the image:**

```bash
docker run --rm myapp:test sh -c "ls /app/.git 2>&1"
# Output: ls: /app/.git: No such file or directory
```

---

## Pitfalls

### Pitfall 1: `COPY . .` with no `.dockerignore`

This is the most common mistake and the most dangerous. A bare `COPY . .` copies literally everything in the context — including `.env`, private keys, and `.git`. If you push this image to a registry, any collaborator can pull the image and extract those files from the layers with standard tools.

**Fix:** Always have a `.dockerignore` before you write `COPY . .`. Better still, consider whether you actually need `COPY . .` or whether targeted copies (as shown above) are more appropriate.

### Pitfall 2: .dockerignore in the wrong place

If you put `.dockerignore` next to the Dockerfile but run `docker build` from a different directory, and the Dockerfile is specified via `-f`, the `.dockerignore` must still be in the **context root** — the directory you pass as the final argument.

```bash
# Context root is . (current directory)
# .dockerignore must be in . not in ./infra/
docker build -f ./infra/Dockerfile .
```

**Fix:** Always co-locate `.dockerignore` with the context root you pass to `docker build`, not necessarily next to the Dockerfile.

### Pitfall 3: Forgetting node_modules (or equivalent)

It is common to run `npm install` locally, then forget that `node_modules` exists and will be sent. The Dockerfile installs dependencies cleanly, but the 200 MB local `node_modules` still inflates every context transfer.

**Fix:** Add `node_modules` (or `venv`, `target`, `.gradle`, etc.) to `.dockerignore`. The image should install its own dependencies from the manifest files — that is the whole point of `COPY package.json ... && RUN npm ci`.

### Pitfall 4: Secrets in intermediate layers

Suppose you have a build step that needs a private key to pull from a private registry or a secret npm token. You might be tempted to do:

```dockerfile
COPY .npmrc ./           # contains NPM_TOKEN=...
RUN npm ci
RUN rm -f .npmrc         # "clean it up"
```

This does not work. The `COPY .npmrc` instruction creates a layer. Even after `RUN rm -f .npmrc` creates a subsequent layer that removes the file, the first layer still exists and is still inspectable. The secret is permanently embedded in the image history.

**Fix:** Use BuildKit's `--secret` mount for build-time secrets. This passes the secret as a temporary file that is never committed to a layer:

```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci
```

And build with:

```bash
docker build --secret id=npmrc,src=.npmrc .
```

The `.npmrc` is available during the `RUN` but is not written to any layer. It never enters the image.

### Pitfall 5: Over-excluding with wildcards

Aggressive patterns like `*` or `**/*` can accidentally exclude source files your Dockerfile needs. A `.dockerignore` that excludes too much will cause confusing `COPY` failures at build time ("no such file or directory in build context").

**Fix:** Be explicit about what you want to exclude rather than starting from "exclude everything and add back." The additive exclusion pattern (exclude known bad directories) is safer than the allowlist-from-scratch pattern (exclude `*` then re-include with `!`) for most projects.

### Pitfall 6: Using ADD when COPY is sufficient

`ADD` with a URL source introduces a remote fetch at build time. The content of that URL can change without the Dockerfile changing, which breaks cache reproducibility. `ADD` with a local archive silently extracts it, which may produce a different directory structure than you expect.

**Fix:** Use `COPY` by default. Use `ADD` only when you explicitly need the auto-extract behavior with a local archive — and add a comment explaining why.

### Pitfall 7: .git is huge and always present

Git repositories accumulate history. A mature project can have a `.git` directory of several hundred megabytes. Unlike `node_modules`, `.git` is invisible until you run `du -sh .git`, and developers rarely think to check it.

**Fix:** `.git` should be in every `.dockerignore` file, always, for every project. There is no build scenario where you need VCS metadata inside an image (if you need the commit hash at runtime, inject it as a build argument: `ARG GIT_COMMIT` and `--build-arg GIT_COMMIT=$(git rev-parse --short HEAD)`).

---

## Terms used

**Build context**
The directory tree that the Docker CLI packages as a tar archive and sends to the builder daemon before any Dockerfile instruction runs. Specified by the `PATH` argument in `docker build PATH`. Everything in the context is available to `COPY` and `ADD` instructions; everything outside it is not.

**Context transfer**
The act of sending the build context from the client to the daemon. Printed as "Sending build context to Docker daemon N bytes." It happens entirely upfront, before the first Dockerfile instruction is parsed by the daemon.

**`.dockerignore`**
A file placed at the context root that lists path patterns to exclude from the build context before transfer. Excludes are applied client-side, so ignored files never touch the daemon.

**`COPY`**
A Dockerfile instruction that copies files or directories from the build context into the image filesystem. Explicit, predictable, and the correct default for moving local files into an image.

**`ADD`**
A Dockerfile instruction that extends `COPY` with two behaviors: automatic URL fetching and automatic tar archive extraction. Recommended only when those extras are specifically needed; use `COPY` otherwise.

**Context root**
The directory passed as `PATH` to `docker build`. All context-relative paths in the Dockerfile (COPY source paths, ADD source paths) are resolved relative to this root. You cannot reference files above the context root.

**Build argument (`ARG`)**
A variable passed at build time via `--build-arg KEY=VALUE`. Useful for injecting non-secret build-time values (like a git commit SHA) without embedding them as files in the context.

**BuildKit secret mount**
A mechanism (`RUN --mount=type=secret,...`) that provides a secret file to a single `RUN` instruction without committing it to any image layer. The correct way to use credentials during a build.

**Intermediate layer**
Every `RUN`, `COPY`, and `ADD` instruction creates a new layer in the image. Files added in earlier layers persist in the layer history even if later layers remove them. Secrets must never enter any layer.

**Negation pattern (`!`)**
A line in `.dockerignore` beginning with `!` that re-includes a previously excluded path. Useful for broad excludes with targeted exceptions (e.g., exclude `*.json` but re-include `package.json`).

---

## Going deeper

**Verify the impact with `docker history`:** Run `docker history myapp:test` to see every layer, its size, and the instruction that created it. This is your primary tool for auditing what ended up in the image and how much space each decision costs.

**Understand layer caching more deeply:** This lesson focused on what gets sent to the builder; L03 covered how the builder decides whether to use a cached layer or rerun an instruction. The two topics interact directly: a well-tuned `.dockerignore` means the context hash changes only when your actual source changes, not when `node_modules` gets a new symlink. Stable contexts mean more reliable cache hits.

**`COPY --link` (BuildKit):** A BuildKit-specific flag that copies files as an independent layer that can be cached and mounted without invalidating the layers above it. Worth understanding once you are comfortable with multi-stage builds and want to push caching further.

**The `--secret` mount in depth:** BuildKit's secret mount system is worth a dedicated study session. Beyond npm tokens, it covers SSH agent forwarding, secret files for pip private indexes, and other credential types that must be present during a build step but absent from the final image.

**Next — Multi-Stage Builds (L05):** Now that you understand what enters the build context and what ends up in layers, you are ready for the most powerful image-size technique: compiling your application in one image and copying only the output artifact into a separate, minimal image. Multi-stage builds let you leave the compiler, the build tools, and all the intermediate debris behind — shipping an image that contains only what needs to run, not everything needed to build.
