# Images vs Containers: The Mental Model
> **The single load-bearing distinction**: an image is a frozen, read-only template; a container is a live process running on top of a thin, ephemeral writable layer.

**Tier:** Beginner  ·  **Lesson handle:** Pull a public image, run it interactively and detached, list running vs. stopped containers, then stop and remove the container while keeping the image — and explain in one paragraph why the image survived but the container's filesystem changes did not.

---

## Intuition

Before you touch a single command, get this picture into your head, because every other Docker concept builds on it.

Imagine a recipe for chocolate chip cookies. The recipe itself is not a cookie. It is a set of instructions, fixed on paper, that you can follow as many times as you want. Every time you follow it you get a fresh batch — you don't consume the recipe, you just use it. The recipe can sit on your shelf indefinitely. You could hand a photocopy to a friend, who would bake their own identical batch.

Now imagine actually baking a batch. The moment you start, you have a live process: a bowl of dough, an oven at temperature, a timer counting down. While it bakes you can add extra chocolate chips to this batch. You can decide to pull it out early. When the batch is done, the cookies exist. They are real and tangible and will eventually be eaten or go stale. If you want another batch, you go back to the recipe, not to the old cookies.

That recipe is the **image**. The live baking session — the running process with its own bowl and its own modifications — is the **container**.

An image is a read-only, layered filesystem snapshot plus some metadata about how to start a process. It lives on your disk, or in a registry like Docker Hub, until you delete it. You never "run out" of an image by using it. You can create a hundred containers from the same image simultaneously and each one gets its own private workspace.

A container is a process (or a small tree of processes) running in an isolated environment. When Docker starts a container from an image, it adds a thin writable layer on top of the image's read-only layers. Everything the container writes — log files, cache files, anything — goes into that writable layer and only that writable layer. The underlying image layers are never touched. When the container stops and you remove it, that writable layer is thrown away. The image is untouched and ready to spawn the next container.

This is the foundational insight: **container state is ephemeral by design**. Unless you deliberately wire in a persistent volume (covered in a later rung), anything your container writes will not survive its own removal. This is not a bug — it is the feature that makes containers predictable, reproducible, and safe to deploy in bulk.

---

## What's Actually Happening

### The union filesystem

Docker images are built as a stack of read-only layers. Each instruction in a Dockerfile produces one layer. When you pull an image, you are pulling those layers to your local disk. The layers are content-addressed: each is identified by a cryptographic hash of its contents. If two images share a base layer, Docker stores that layer only once. This is why pulling a second image from the same base is dramatically faster than the first pull — most of the work is already done.

When a container starts, the Docker engine (specifically the storage driver, typically OverlayFS on Linux) mounts all the image's read-only layers together as a unified view and places a fresh, empty read-write layer on top. From inside the container, the filesystem looks like one coherent tree. The container process has no idea it is looking at a stack of layers. It just sees files.

If the container reads a file that lives in a lower read-only layer, it reads it directly from there. If it writes to that file, the storage driver copies the file up into the writable layer first (a "copy-on-write" operation), then modifies the copy. The original in the read-only layer is never changed. Other containers running from the same image still see the original.

When the container is removed, the writable layer is deleted. The read-only layers that form the image remain on disk exactly as they were.

### What "running" actually means

A container is not a virtual machine. It is not emulating hardware. It is an ordinary Linux process (or group of processes) that the kernel isolates using two long-standing Linux kernel primitives:

- **Namespaces** — each container gets its own view of the process table, network interfaces, hostname, mount points, and user IDs. The container thinks it is alone on a machine. It cannot see the host's other processes, and by default it cannot reach other containers.
- **cgroups** (control groups) — the kernel uses cgroups to enforce resource limits. You can cap a container's CPU shares, memory ceiling, and I/O bandwidth. Without cgroups, a runaway container could starve the host.

Because there is no hypervisor and no hardware emulation, a container starts in milliseconds. The process that runs inside the container is literally listed in your host's process table — you can see it with `ps aux` on the host. The isolation is real, but it is logical, not physical.

### The registry-pull-run loop

Images can live in three places:

1. **A registry** — Docker Hub is the default public registry. Private registries (AWS ECR, GitHub Container Registry, self-hosted) work the same way. An image in a registry is identified by a name and a tag, like `nginx:1.27-alpine`, or more precisely by a digest, like `nginx@sha256:abc123...`.
2. **Your local image cache** — when you pull or build an image it lands here. `docker images` shows everything in the local cache.
3. **A running or stopped container** — the container has its own writable layer layered on top of the cached image layers.

The loop is:
```
registry  --pull-->  local image cache  --run-->  container
```

`docker run` compresses the pull and run steps: if the image is not in your local cache, Docker pulls it automatically before starting the container.

### Tags, digests, and what "latest" actually is

A **tag** is a human-readable label pointing to a specific image manifest. `nginx:latest` is a tag. Tags are mutable — the owner of an image can push a new version of the image under the same tag at any time. If you pull `nginx:latest` today and again next week, you might get different bytes.

A **digest** (`nginx@sha256:...`) is immutable. It is the hash of the image manifest. If you pin to a digest, you are guaranteed to get exactly the same image bytes every time, regardless of what the tag owner does later.

For learning and exploration, tags are fine. For production deployments, pinning to a digest is a best practice (covered in depth on rung 10).

### Image names and what the parts mean

The full name of an image has up to four parts:

```
[registry/][owner/]name[:tag]
```

Examples:
- `nginx` — short for `docker.io/library/nginx:latest`
- `nginx:1.27-alpine` — the `1.27-alpine` variant from the official nginx image
- `myorg/myapp:v2.1` — a user or organization image on Docker Hub
- `ghcr.io/myorg/myapp:sha-abc1234` — same app on GitHub Container Registry

When the registry is omitted, Docker Hub is assumed. When the tag is omitted, `latest` is assumed. `latest` is just a convention — it is not magic.

---

## The Workflow (copy this)

Work through these steps in order. Type every command yourself; do not copy-paste blindly. The goal is to build muscle memory for the loop.

### Step 1 — pull an image without running it

```bash
docker pull nginx
```

Docker fetches the `nginx:latest` image from Docker Hub and stores it in your local cache. You will see individual layer pull progress. Notice that layers are downloaded in parallel.

### Step 2 — inspect your local image cache

```bash
docker images
```

You will see a table with columns: REPOSITORY, TAG, IMAGE ID, CREATED, SIZE. The IMAGE ID is a shortened form of the image's content hash. Note the size — for nginx it is typically in the tens to low hundreds of megabytes depending on the variant.

```
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
nginx        latest    a72860cb95fd   2 weeks ago    192MB
```

The image is on your machine. No container exists yet.

### Step 3 — run an interactive container

```bash
docker run -it --name mybox nginx bash
```

Flag breakdown:
- `-i` — keep stdin open (interactive)
- `-t` — allocate a pseudo-TTY (gives you a proper shell prompt)
- `--name mybox` — give the container a human-readable name instead of the random one Docker generates
- `nginx` — the image to use
- `bash` — override the default startup command with a bash shell

You are now inside the container. Your prompt changes to something like `root@a72860cb95fd:/#`. You are root inside the container (this is a beginner default; running as root is something to fix on rung 6).

Try creating a file:

```bash
echo "hello from inside" > /tmp/myfile.txt
cat /tmp/myfile.txt
```

The file exists inside this container's writable layer. Now exit:

```bash
exit
```

You are back on your host. The container stopped when the shell exited.

### Step 4 — list all containers, including stopped ones

```bash
docker ps -a
```

The `-a` flag means "all" — without it, `docker ps` shows only running containers.

```
CONTAINER ID   IMAGE   COMMAND   CREATED          STATUS                     NAMES
a72860cb95fd   nginx   "bash"    2 minutes ago    Exited (0) 1 minute ago    mybox
```

The container is stopped (`Exited`), not deleted. It still occupies disk space because its writable layer still exists. If you started it again with `docker start -ai mybox`, `/tmp/myfile.txt` would still be there — the layer persists as long as the container object exists.

### Step 5 — run a detached container

```bash
docker run -d --name webserver -p 8080:80 nginx
```

Flag breakdown:
- `-d` — detached mode; the container runs in the background
- `-p 8080:80` — publish the container's port 80 to your host's port 8080
- `nginx` — this time we don't override the command, so nginx starts normally

Docker prints the container ID and returns your prompt immediately. The container is running in the background.

Verify it is running:

```bash
docker ps
```

```
CONTAINER ID   IMAGE   COMMAND                  CREATED         STATUS         PORTS                  NAMES
b3c1d2e4f5a6   nginx   "/docker-entrypoint.…"   5 seconds ago   Up 4 seconds   0.0.0.0:8080->80/tcp   webserver
```

Open `http://localhost:8080` in a browser. You should see the nginx welcome page. That page is being served by a process inside the container.

### Step 6 — inspect the running container's logs

```bash
docker logs webserver
```

This shows stdout and stderr from the container process. Every request you made to `localhost:8080` appears in the nginx access log here.

You can follow logs in real time with:

```bash
docker logs -f webserver
```

Press Ctrl-C to stop following (this does not stop the container).

### Step 7 — stop the running container

```bash
docker stop webserver
```

Docker sends SIGTERM to the main process inside the container. If the process does not exit within a grace period (default: 10 seconds), Docker sends SIGKILL. The container transitions to the `Exited` state. Confirm:

```bash
docker ps -a
```

Both `mybox` and `webserver` now appear as `Exited`.

### Step 8 — remove the containers

```bash
docker rm mybox webserver
```

You can name multiple containers on one line. This permanently deletes both containers and their writable layers. Confirm they are gone:

```bash
docker ps -a
```

Empty output (or only containers from other sessions).

### Step 9 — confirm the image is still there

```bash
docker images
```

```
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
nginx        latest    a72860cb95fd   2 weeks ago    192MB
```

The image survived. You removed the containers — the live instances with their writable layers — but the image itself, the frozen template, was never touched. You can spin up a hundred new containers from it right now.

### Step 10 — remove the image (optional cleanup)

```bash
docker rmi nginx
```

This deletes the image from your local cache. If you run a container from it again, Docker will re-pull it from the registry. Note: `docker rmi` will refuse to delete an image if a container (even a stopped one) still references it. You must remove the containers first.

---

## Produce the Artifact

Write one paragraph — by hand, in your own words, without looking at the lesson — that explains the following scenario to a skeptical colleague:

> "I ran a container, edited a config file inside it, stopped the container, removed it, and then ran a new container from the same image. The config change was gone. Why?"

Your answer should mention: the image's read-only layers, the container's writable layer, what happens to that layer on `docker rm`, and why the image itself was unaffected.

Here is a skeleton to fill in. Do not copy it verbatim — it is scaffolding, not a script.

---

**Your explanation (fill this in):**

When you edited the config file inside the container, the change went into ______. This layer sits on top of the image's ______ layers, which are never modified. The image itself is a ______, so running a second container from the same image gives you a ______ writable layer — completely separate from the first one. When you ran `docker rm`, Docker ______. The image was untouched because ______.

---

Once you can write that paragraph fluidly, you have internalized this rung's core concept.

---

## Pitfalls

### Pitfall 1: Confusing `docker ps` (running only) with `docker ps -a` (all)

**Symptom:** You run a container, it exits, you type `docker ps`, and it seems to have vanished. You run it again. Now you have two stopped containers silently accumulating on disk.

**Fix:** Almost always use `docker ps -a` when you are debugging or cleaning up. Use plain `docker ps` only when you specifically want "what is running right now."

### Pitfall 2: Thinking `docker stop` deletes the container

**Symptom:** You stop a container and assume it is gone. Days later, `docker ps -a` shows dozens of stopped containers eating disk space.

**Fix:** `docker stop` puts the container in the `Exited` state. The container object and its writable layer still exist. To truly clean up you need `docker rm`. For one-shot containers you know you will not restart, use `docker run --rm` — this flag automatically removes the container when it exits.

```bash
docker run --rm nginx echo "I disappear when done"
```

### Pitfall 3: Assuming `latest` is always up to date

**Symptom:** You pull `nginx:latest`, do some work, come back two months later, pull again, and now the image has different software versions. Your tests fail.

**Fix:** Understand that `latest` is a tag like any other — the image owner controls what it points to. For reproducibility, pin to a specific version tag like `nginx:1.27-alpine`. For true reproducibility, pin to a digest. For learning, `latest` is fine.

### Pitfall 4: Trying to `docker rmi` an image while a container still references it

**Symptom:**
```
Error response from daemon: conflict: unable to delete a72860cb95fd (must be forced) — 
image is referenced in one or more repositories / used by stopped container b3c1d2e4f5a6
```

**Fix:** Remove the container(s) first, then remove the image.

```bash
docker rm mybox webserver
docker rmi nginx
```

Or use `docker rmi -f` to force — but understand you are telling Docker to untag the image; the layers will not be garbage collected until all containers referencing them are gone.

### Pitfall 5: Writing important data inside the container and then removing it

**Symptom:** You run a database container, populate it with data, remove the container, and the data is gone forever.

**Fix:** Never rely on the container's writable layer for data you care about. Use a Docker volume or a bind mount to persist data to a location outside the container's lifecycle. This is covered in depth on rung 7.

### Pitfall 6: Running everything as root inside the container

**Symptom:** When you run `bash` inside a container derived from most official images, you land as root. This feels fine for experimentation but is a security problem in production — if a process inside the container escapes the namespace isolation, it has root on the host.

**Fix:** For this beginner rung, just be aware of it. Rung 6 teaches you how to create a non-root user in your Dockerfile and drop privileges before the main process starts.

### Pitfall 7: Forgetting the difference between the image ID and the container ID

**Symptom:** You copy the ID from `docker images` and try to use it in `docker rm`. Docker says it cannot find the container.

**Fix:** `docker images` shows image IDs. `docker ps -a` shows container IDs. They are different objects with different IDs. Use names (set with `--name`) to avoid confusion:

```bash
docker run --name myapp myimage
docker stop myapp
docker rm myapp
```

Names are mandatory for containers you intend to manage by hand. Auto-generated names like `romantic_turing` are cute but hard to type.

### Pitfall 8: Port conflicts when running multiple containers

**Symptom:** You try to run a second container with `-p 8080:80` and get:

```
Error starting userland proxy: listen tcp4 0.0.0.0:8080: bind: address already in use
```

**Fix:** A host port can only be bound by one process at a time. Either stop the first container, or map the second container to a different host port:

```bash
docker run -d -p 8081:80 --name webserver2 nginx
```

The container's internal port (80) does not matter — you can have many containers all listening on port 80 internally; what matters is that each maps to a different host port.

---

## Terms Used

**Image**
A read-only, layered filesystem snapshot plus metadata (environment variables, default command, exposed ports, etc.). An image is a template. It does not run; it is used to create containers. Stored in your local image cache and in registries.

**Container**
A running (or stopped) instance created from an image. Each container has its own writable layer on top of the image's read-only layers. The container's writable layer is ephemeral — it is discarded when the container is removed.

**Layer**
A discrete unit of filesystem change within an image. Images are composed of a stack of layers. Layers are content-addressed (identified by hash) and shared across images that descend from the same base.

**Writable layer (container layer)**
The thin read-write layer added on top of an image's read-only layers when a container starts. All writes the container makes go here. Discarded on `docker rm`.

**Copy-on-write (CoW)**
The mechanism by which a container appears to modify a file that lives in a read-only image layer: the storage driver copies the file into the writable layer before modifying it. The original in the image layer is never changed.

**Registry**
A server that stores and distributes images. Docker Hub is the default public registry. Organizations often run private registries (AWS ECR, GitHub Container Registry, etc.).

**Tag**
A human-readable label pointing to a specific image manifest within a repository. Tags are mutable — they can be moved to point to a newer image. Example: `nginx:1.27-alpine`.

**Digest**
An immutable content-addressed identifier for an image manifest, in the form `sha256:<hash>`. Pinning to a digest guarantees byte-for-byte reproducibility.

**Namespace (Linux)**
A kernel mechanism that gives a process its own isolated view of system resources: process IDs, network interfaces, hostname, filesystem mount points, user IDs. Docker uses namespaces to isolate containers from each other and from the host.

**cgroup (control group)**
A Linux kernel mechanism for limiting and accounting for resource usage (CPU, memory, I/O) of a group of processes. Docker uses cgroups to enforce resource limits on containers.

**`docker pull`**
Downloads an image from a registry to your local image cache. Fetches only layers not already present locally.

**`docker images`**
Lists images in the local image cache.

**`docker run`**
Creates and starts a container from an image. If the image is not cached locally, pulls it first. Accepts a large number of flags for ports, volumes, names, resource limits, and more.

**`docker ps`**
Lists running containers. With the `-a` flag, lists all containers including stopped ones.

**`docker stop`**
Sends SIGTERM to the main process of a running container, then SIGKILL after a grace period. Transitions the container to `Exited` state. Does not delete the container.

**`docker rm`**
Deletes a stopped container and its writable layer. Irreversible.

**`docker rmi`**
Deletes an image from the local cache. Will refuse if any container (even stopped) still references the image.

**`docker logs`**
Streams the stdout/stderr output of a container's main process.

**Detached mode (`-d`)**
Running a container in the background. Docker returns the container ID and your shell prompt immediately.

**Interactive mode (`-it`)**
Running a container with an attached terminal (`-t`) and open stdin (`-i`), allowing you to interact with a shell inside the container.

**Port publishing (`-p host:container`)**
Forwards a port on the host to a port inside the container. Without this, the container's ports are reachable only from within Docker's internal network.

**`--rm`**
A `docker run` flag that automatically removes the container when it exits. Useful for one-shot containers.

---

## Going Deeper

### What to study next

**On this rung's mechanics:**
- Read the Docker documentation page on storage drivers and OverlayFS. Understanding why copy-on-write is fast (reading from lower layers is nearly zero-cost; only the first write to a file triggers a copy) will demystify a lot of Docker performance behavior.
- Look up `docker inspect <container>` and `docker inspect <image>`. The JSON output is verbose, but scanning it once makes the mental model concrete: you can literally see the layer IDs stacked up, the writable layer path on disk, the environment variables baked into the image, the command that will run, and the networking configuration.
- Run `docker system df` to see a breakdown of how much disk space images, containers, and volumes are consuming. When your disk fills up with dangling images, `docker system prune` is your friend — but read its output before confirming.

**Useful variations to try:**
- `docker run --rm -it alpine sh` — Alpine Linux is a tiny (under 10 MB) image. Its shell is `sh`, not `bash`. Try it for quick throwaway experiments; it pulls in seconds.
- `docker exec -it webserver bash` — while `webserver` is running, `exec` opens a second shell inside the same container without stopping it. This is how you debug a running container.
- `docker cp mybox:/tmp/myfile.txt ./myfile.txt` — copies a file out of a stopped container to your host. Useful for rescuing data before `docker rm`.

**On the registry side:**
- Visit `hub.docker.com` and browse the official images. Read the page for `nginx` or `postgres`. Notice the different tags and what the variants (`-alpine`, `-slim`, `-bookworm`) mean. This prepares you for rung 6's discussion of base image choice.

### Bridge to rung 2

You have now used images that someone else built. Rung 2 teaches you how to produce your own image by writing a Dockerfile. You will author the build recipe — the thing that creates the frozen template — rather than just pulling and running someone else's. The loop becomes: write Dockerfile → `docker build` → `docker run` → your own application container.

Everything from this rung applies directly: the image you build will be the same kind of read-only layered template, your containers will get the same ephemeral writable layer, and `docker images` / `docker ps` / `docker rm` work identically. The new skill is authoring the recipe, not consuming it.
