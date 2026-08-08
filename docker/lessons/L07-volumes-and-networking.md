# Persistence and Networking
> **Containers talk and containers forget — unless you teach them otherwise**: connect containers by name on a user-defined network and attach a named volume so state survives a recreate.

**Tier:** Advanced  ·  **Lesson handle:** Run two containers on a user-defined network so one resolves the other by name, attach a named volume to persist one service's data across a container recreate, and prove the data survived by destroying and re-running the container.

---

## Intuition

Picture a hotel. Every room is self-contained: fresh towels, fresh mini-bar, no trace of the previous guest. Check out, check in — the room resets. That's a container's filesystem by default. It has exactly one writable layer added on top of the read-only image, and when the container is removed, that layer is thrown away. Docker calls this the **union filesystem**: the container sees one coherent view of all the image layers plus its own writable scratch space on top, but nothing in that scratch space survives the container's death.

Now add two things to the hotel metaphor:

1. **A safe-deposit box in the lobby** — valuables you check in never disappear, even if you switch rooms or the hotel burns down your old room. That's a **named volume**: Docker manages it on the host outside any container's lifecycle.

2. **An internal phone system where you dial by room name, not room number** — you say "connect me to the database room" and the hotel switchboard figures out the current number. That's Docker's **user-defined bridge network** with built-in DNS: containers resolve each other by the name they were given at run time, not by IP address (which can change on every restart).

Every production system you will ever build needs both. Data that lives only inside a container is data waiting to be lost. Services that find each other by hard-coded IP are fragile the moment anything restarts. This lesson makes both problems go away.

---

## What's actually happening

### The container filesystem stack

When Docker creates a container from an image, the kernel's overlay filesystem (OverlayFS on most Linux hosts) mounts all the image layers as a read-only lower directory and adds a single writable upper directory on top. Reads fall through to whichever layer owns the file. Writes go into the upper layer using copy-on-write: the first write to any file copies it from the image layer into the writable layer, then modifies it there. Deletes are implemented by placing a "whiteout" entry in the upper layer.

The upper layer lives at a path deep inside `/var/lib/docker/overlay2/` on the host. When you run `docker rm`, Docker deletes that directory. All accumulated state — log files, database pages, uploaded files, anything — is gone.

**Mounts punch through this stack.** A volume or bind mount tells OverlayFS: for this specific path inside the container, bypass the union filesystem entirely and use this host-side directory instead. Writes go directly to the host, reads come directly from the host. The container lifecycle has zero effect on that data.

### Three kinds of mounts

| Kind | Where data lives | Who manages it | Good for |
|---|---|---|---|
| **Named volume** | Under Docker's storage root (`/var/lib/docker/volumes/`) | Docker daemon | Databases, persistent app state — anything that must survive container recreates |
| **Bind mount** | Any path you name on the host | You | Local development (mount your source tree into the container), sharing config files from the host |
| **tmpfs** | RAM only, never touches disk | Kernel | Scratch space, secrets that must not be written to disk, high-speed ephemeral caches |

For production persistence, named volumes are almost always the right answer. They decouple your data lifetime from both the container lifetime and your host directory layout. They can be backed up, moved to a volume plugin, and inspected with `docker volume inspect`. Bind mounts work beautifully for development because you can edit files on the host and the container sees changes instantly, but they tie your container to a specific host path and create file-ownership friction when the container runs as a non-root user.

### Networking: the default bridge problem

Every container you have run so far attached itself to a network called `bridge` (also called `docker0`). The default bridge has one big limitation: **it provides no DNS**. Containers on the default bridge can reach each other only by IP address, and IPs are assigned dynamically at creation time. If you restart a container, its IP may change. That means hard-coding IPs is fragile, and there is no built-in name-resolution to save you.

The fix is a **user-defined bridge network**. When you create a network with `docker network create`, Docker enables its embedded DNS server for that network. Every container on the network is registered by its `--name` flag (and by any `--network-alias` you specify). Another container on the same network can open a TCP connection to `http://db:5432` and Docker's DNS will resolve `db` to the correct container IP, even after a restart.

The embedded DNS is per-network and scoped. A container on network A cannot resolve names from network B. This is a security feature: services are isolated by default, and you explicitly connect a container to a network to grant it access.

```mermaid
sequenceDiagram
    participant Web as web container
    participant DNS as embedded DNS
    participant DB as db container
    Web->>DNS: resolve "db"
    DNS-->>Web: return db container's current IP
    Web->>DB: open TCP connection
```

*Name-based discovery survives restarts because the lookup happens fresh each time, not because the IP is stable.*

### Port publishing vs. exposure

There is a widespread confusion between two related but distinct concepts:

- **`EXPOSE` in a Dockerfile / `--expose` flag** — this is documentation. It does nothing at the network level. It tells humans (and tools like Compose) which ports the service uses, but does not make those ports reachable from outside Docker's network.

- **`-p host_port:container_port` (publish)** — this actually opens a port on the host's network interface and forwards traffic into the container. Without `-p`, the port is unreachable from outside.

Within a user-defined network, **all ports are reachable between containers without publishing**. If your web container needs to talk to your database container on port 5432, you do not publish 5432 to the host at all — you just put both containers on the same user-defined network and open a connection to `db:5432` from the web container. Publishing 5432 to the host would be a security mistake: it would make your database reachable from outside the machine.

You only publish a port when something *outside Docker* needs to reach it — a browser hitting your web server, a developer's psql client connecting to a dev database, a load balancer forwarding traffic to your app.

### Volume ownership and the non-root user

This is the most common advanced pitfall. From rung 6 you learned to run containers as a non-root user. Named volumes are created by Docker as root-owned by default. When your non-root process tries to write to the volume mount point, it gets `Permission denied`.

There are two clean solutions:

1. **Use a numeric UID that matches the volume ownership.** In your Dockerfile, `chown` the intended mount point directory to your app user, then make the directory exist. Docker will use the directory's permissions as the seed when it initializes a new named volume. Specifically: if the image has the mount-point directory owned by UID 1001, and Docker creates a fresh named volume to mount there, Docker copies the directory's ownership from the image into the volume. This is called **volume initialization from the image.**

2. **Use an entrypoint script that chowns the mount at startup.** Run briefly as root, fix permissions, then `exec` the real process as the app user. This works for pre-existing volumes that were created with wrong ownership.

The initialization-from-image approach is cleaner. The entrypoint script is more robust against volumes created externally or populated by backup restores.

---

## The workflow (copy this)

Work through these steps in order. By the end you will have a Redis container persisting its data to a named volume and a simple client container that finds Redis by name on a user-defined network — and you will prove the data survived a complete container destruction.

**Step 1: Create the user-defined network.**

```bash
docker network create app-net
```

Verify it exists:

```bash
docker network ls
```

You should see `app-net` with driver `bridge`.

**Step 2: Create a named volume.**

```bash
docker volume create redis-data
```

Inspect it to see where Docker will store it on the host:

```bash
docker volume inspect redis-data
```

Note the `Mountpoint` field — that path on your host is where the data will live.

**Step 3: Run Redis on the network, attached to the volume.**

```bash
docker run -d \
  --name redis \
  --network app-net \
  -v redis-data:/data \
  redis:alpine redis-server --save 60 1 --loglevel warning
```

Breaking this down:
- `--name redis` — this is the DNS name other containers will use to reach it.
- `--network app-net` — joins our user-defined network.
- `-v redis-data:/data` — mounts the named volume at `/data`, which is where Redis writes its RDB snapshot.
- `redis-server --save 60 1` — tells Redis to save to disk if at least 1 key changed in the last 60 seconds. Without this, Redis is in-memory only and the volume would be empty.

**Step 4: Write a key into Redis.**

Use a one-shot client container on the same network. Because it's on `app-net`, it can resolve `redis` by name:

```bash
docker run --rm \
  --network app-net \
  redis:alpine \
  redis-cli -h redis SET persistent-key "hello from L07"
```

You should see `OK`.

Read it back to confirm:

```bash
docker run --rm \
  --network app-net \
  redis:alpine \
  redis-cli -h redis GET persistent-key
```

You should see `"hello from L07"`.

**Step 5: Force Redis to flush to disk, then destroy the container.**

Redis's `--save 60 1` means it flushes every 60 seconds if there's a dirty key. For this exercise, trigger an immediate save with `BGSAVE`:

```bash
docker run --rm \
  --network app-net \
  redis:alpine \
  redis-cli -h redis BGSAVE
```

Wait a moment, then destroy the Redis container completely:

```bash
docker stop redis && docker rm redis
```

The container is gone. If the data were stored in the container's writable layer, it would be gone too. But the volume `redis-data` still exists — verify:

```bash
docker volume ls
```

**Step 6: Re-create the Redis container from scratch.**

Same command as Step 3 — same network, same volume:

```bash
docker run -d \
  --name redis \
  --network app-net \
  -v redis-data:/data \
  redis:alpine redis-server --save 60 1 --loglevel warning
```

**Step 7: Prove the key survived.**

```bash
docker run --rm \
  --network app-net \
  redis:alpine \
  redis-cli -h redis GET persistent-key
```

You should see `"hello from L07"` again. The container died; the data did not.

**Step 8: Inspect the network to see who's on it.**

```bash
docker network inspect app-net
```

Look for the `Containers` section. You will see the Redis container listed with its IP and its name. Any other container you run with `--network app-net` would appear here and could resolve `redis` by that name.

**Step 9: Clean up.**

```bash
docker stop redis
docker rm redis
docker network rm app-net
docker volume rm redis-data
```

Note that `docker volume rm` requires the volume to be unused (not mounted by any running container). This is intentional: Docker protects you from accidentally deleting data that is in use.

---

## Produce the artifact

Here is a self-contained shell script that encodes the full workflow above. Save it as `l07-demo.sh`, `chmod +x` it, and run it end-to-end:

```bash
#!/usr/bin/env bash
# L07 demo: named volume + user-defined network + DNS-based discovery
set -euo pipefail

NETWORK=app-net
VOLUME=redis-data
CONTAINER=redis
IMAGE=redis:alpine

echo "==> Creating network and volume"
docker network create "$NETWORK" 2>/dev/null || echo "(network already exists)"
docker volume create "$VOLUME"

echo "==> Starting Redis"
docker run -d \
  --name "$CONTAINER" \
  --network "$NETWORK" \
  -v "$VOLUME:/data" \
  "$IMAGE" redis-server --save 60 1 --loglevel warning

echo "==> Waiting for Redis to be ready"
sleep 2

echo "==> Writing a key"
docker run --rm --network "$NETWORK" "$IMAGE" \
  redis-cli -h "$CONTAINER" SET persistent-key "hello from L07"

echo "==> Reading the key back"
VALUE=$(docker run --rm --network "$NETWORK" "$IMAGE" \
  redis-cli -h "$CONTAINER" GET persistent-key)
echo "Got: $VALUE"

echo "==> Forcing flush to disk"
docker run --rm --network "$NETWORK" "$IMAGE" \
  redis-cli -h "$CONTAINER" BGSAVE
sleep 2

echo "==> Destroying the container"
docker stop "$CONTAINER" && docker rm "$CONTAINER"

echo "==> Volume still exists:"
docker volume inspect "$VOLUME" --format '  Mountpoint: {{ .Mountpoint }}'

echo "==> Re-creating Redis from scratch"
docker run -d \
  --name "$CONTAINER" \
  --network "$NETWORK" \
  -v "$VOLUME:/data" \
  "$IMAGE" redis-server --save 60 1 --loglevel warning
sleep 2

echo "==> Proving data survived"
RECOVERED=$(docker run --rm --network "$NETWORK" "$IMAGE" \
  redis-cli -h "$CONTAINER" GET persistent-key)
echo "Recovered: $RECOVERED"

if [ "$RECOVERED" = "hello from L07" ]; then
  echo "PASS: data survived the container recreate"
else
  echo "FAIL: expected 'hello from L07', got '$RECOVERED'"
  exit 1
fi

echo "==> Cleaning up"
docker stop "$CONTAINER" && docker rm "$CONTAINER"
docker network rm "$NETWORK"
docker volume rm "$VOLUME"
echo "Done."
```

Run it. The final line should be `PASS: data survived the container recreate`. If it is, you have demonstrated — not just read about — the two most important properties of production container operation: state that outlives containers, and services that find each other by name.

---

## Pitfalls

### Pitfall 1: Writing data inside the container and wondering why it disappeared

**Symptom:** You run a database, insert records, stop and rm the container, start a new one — all the records are gone.

**Cause:** No volume was mounted. All writes went into the container's writable layer, which `docker rm` deletes.

**Fix:** Always attach a named volume to any path the database or app writes persistent data to. Check the image's documentation for which path it uses — Redis uses `/data`, Postgres uses `/var/lib/postgresql/data`, MySQL uses `/var/lib/mysql`. Mount that path.

---

### Pitfall 2: Using the default bridge and wondering why DNS does not work

**Symptom:** You try to connect from one container to another using a hostname and get `Name or service not known` or `getaddrinfo ENOTFOUND`.

**Cause:** Both containers are on the default `bridge` network, which has no DNS.

**Fix:** Create a user-defined network with `docker network create` and start all containers with `--network <your-network>`. DNS resolution by container name works automatically.

---

### Pitfall 3: Publishing every port "to be safe"

**Symptom:** You add `-p 5432:5432` to your database container even though only your web container (also in Docker) needs to reach it. Now your database is reachable from your host's loopback interface (and potentially from other machines on the network).

**Cause:** Misunderstanding that published ports are for *external* access only.

**Fix:** If only Docker containers need a port, do not publish it. Put the containers on a shared user-defined network. Container-to-container traffic within the network needs no port publishing.

---

### Pitfall 4: Permission denied when a non-root container writes to a volume

**Symptom:** Your container runs as UID 1001, but the volume mount is owned by root. The process crashes with `EACCES` or `Permission denied` immediately on startup.

**Cause:** Docker creates new volumes as root-owned. Your non-root user cannot write to them.

**Fix (preferred):** In your Dockerfile, create the mount-point directory and `chown` it to your app user before the final `USER` instruction. Docker will use this ownership to initialize a fresh named volume:

```dockerfile
RUN mkdir -p /data && chown 1001:1001 /data
USER 1001
```

**Fix (for pre-existing volumes):** Add a brief root-phase entrypoint that fixes ownership, then re-execs as the app user:

```bash
#!/bin/sh
# entrypoint.sh — run as root, then drop
chown -R 1001:1001 /data
exec su-exec 1001 "$@"
```

(`su-exec` is a minimal setuid helper common in Alpine-based images. The equivalent on Debian-based images is `gosu`.)

---

### Pitfall 5: Bind-mounting a host directory and hitting ownership problems in development

**Symptom:** You bind-mount your project directory into a container for local development. The container process, running as a non-root user, cannot write to the mounted files — or it writes files that come out owned by an unexpected UID on the host.

**Cause:** UIDs are matched numerically between host and container. If your host user is UID 1000 and the container user is UID 1001, they do not share ownership — even if both are called "appuser."

**Fix:** Match UIDs explicitly. Set the container's app user UID in the Dockerfile to match your host user's UID. Alternatively, in pure-development scenarios, run the container with `--user $(id -u):$(id -g)` to run as your exact host UID. For production, use named volumes (not bind mounts) and let Docker manage ownership.

---

### Pitfall 6: Connecting to a container before it is ready

**Symptom:** Your client container starts immediately after your server container and tries to connect — but the server process has not finished initializing and the connection is refused.

**Cause:** Being on the same network means DNS resolution succeeds from the first moment the server container exists and is registered. It does not mean the *process inside* is ready to accept connections.

**Fix:** Build retry logic into your client's startup. Use a loop with `redis-cli ping` or a similar readiness probe before attempting real operations. This is also what `healthcheck` in Compose solves — but at the orchestration layer. The lesson here: DNS resolves, but process readiness is separate from container existence. This theme deepens in rung 8 (Compose) and rung 9 (signals and PID 1).

---

### Pitfall 7: Forgetting that `docker volume rm` is permanent

**Symptom:** You run `docker volume rm my-volume` to clean up, realize later the database on that volume had data you needed.

**Cause:** Volume deletion is not recoverable. Docker does not ask for confirmation.

**Fix:** Treat volume deletion with the same respect as `rm -rf` on a directory full of user data. Before deleting a production volume, take a backup. The standard pattern is to spin up a throwaway container that mounts the volume and tars the contents to stdout, piped into a file on the host:

```bash
docker run --rm \
  -v my-volume:/data:ro \
  -v "$(pwd):/backup" \
  alpine \
  tar czf /backup/my-volume-backup.tar.gz -C /data .
```

---

## Terms used

**Union filesystem (OverlayFS)**
The kernel mechanism that presents multiple read-only image layers and one writable container layer as a single coherent directory tree. Writes use copy-on-write semantics; the image layers are never modified.

**Writable container layer**
The thin, mutable layer added on top of the read-only image layers when a container is created. It is the only part of the container filesystem that changes at runtime, and it is deleted when the container is removed.

**Named volume**
A Docker-managed persistent storage unit, stored under Docker's data root on the host (typically `/var/lib/docker/volumes/`). Its lifetime is independent of any container. Created with `docker volume create` or automatically on first use in a `-v` flag.

**Bind mount**
A mount that maps a specific host filesystem path directly into a container path. The host path must exist. Useful for development; couples the container to a particular host layout.

**tmpfs mount**
A mount backed by host RAM, never written to disk. Data vanishes when the container stops. Used for secrets that must not touch disk, or for high-speed scratch space.

**Volume initialization from image**
When Docker creates a fresh named volume and mounts it at a directory that already exists in the image, Docker copies the directory's contents (including ownership and permissions) into the new volume. This is the mechanism that lets you pre-seed volume ownership from the Dockerfile.

**User-defined bridge network**
A Docker network created with `docker network create`, using the bridge driver. Unlike the default bridge, it provides built-in DNS: containers on the network resolve each other by container name.

**Embedded DNS**
The DNS resolver Docker runs internally for user-defined networks. When a container on the network opens a connection to a hostname, Docker intercepts the DNS query and resolves it to the IP of the container with that name (or alias) on the same network.

**Port publishing (`-p`)**
The act of forwarding a port on the host's network interface into a container. Syntax: `-p HOST_PORT:CONTAINER_PORT`. Required for anything outside Docker to reach a container. Not needed for container-to-container communication on a shared network.

**`EXPOSE`**
A Dockerfile instruction (and `--expose` runtime flag) that documents which ports a container listens on. Does not publish the port; has no effect on reachability. Consumed by Docker Compose and tooling as metadata.

**Network alias**
An alternative DNS name for a container on a network, set with `--network-alias`. Allows a container to be reachable under multiple names, or for a name to be shared by multiple containers (Docker will round-robin DNS responses). Useful for service-name abstraction.

**`chown`**
The Unix command to change file ownership. In a Dockerfile context, used to set the owner of directories that will become volume mount points, so that a non-root process can write to them.

**`su-exec` / `gosu`**
Minimal Unix utilities for switching the running user inside an entrypoint script. More correct than shell `su` for container use because they replace the shell process rather than spawning a child, ensuring the real process is PID 1 in the resulting exec chain.

---

## Going deeper

**Backup and restore patterns for named volumes.** The tar-over-container pattern shown in the Pitfalls section generalizes into a robust backup strategy. Study it: `docker run --rm -v my-volume:/data:ro alpine tar czf - -C /data .` piped to a local file (or S3 via the AWS CLI in a different container) is the foundation of most container-native backup schemes.

**Volume drivers.** Docker's volume plugin API allows storage backends beyond the local filesystem — NFS mounts, cloud block storage (AWS EBS, GCP Persistent Disk), distributed storage (Ceph, GlusterFS). In orchestrated environments you will encounter these as StorageClass objects in Kubernetes. The mental model you learned here — volumes decouple data from containers — is identical.

**Network drivers beyond bridge.** The bridge driver is for single-host networking. `host` (Linux only) removes network isolation entirely, giving the container the host's network stack directly. `overlay` is the driver for multi-host networks used by Docker Swarm and Kubernetes. The concepts of isolation, DNS, and port publishing carry over; only the scope changes.

**`docker network connect` and `docker network disconnect`.** You can attach a running container to an additional network, or remove it from one, without restarting. This is useful for debugging: you can temporarily put a diagnostic container onto a production service's network to inspect traffic, then remove it.

**Healthchecks as a readiness gate.** Pitfall 6 above points at the gap between "container exists" and "process is ready." The `HEALTHCHECK` Dockerfile instruction and the `healthcheck` key in Compose let you define a probe command that Docker runs periodically. Only containers that pass their healthcheck are considered healthy. Rung 8 shows how Compose uses this to sequence startup. Rung 9 explains why getting signals right matters just as much as getting readiness right.

**The next rung — Compose — is where this all becomes declarative.** Instead of a shell script of `docker run` flags, you will write a single `compose.yaml` file that captures your network, volumes, services, healthchecks, and startup order in one version-controlled artifact. Everything you learned about `--network`, `-v`, `-p`, and `--name` maps directly onto Compose keys. The translation is close to mechanical — which means the concepts from this lesson are load-bearing for everything that follows.
