# Multi-Container Apps with Compose
> **One file, one command**: Compose turns a pile of `docker run` flags into a declarative, version-controlled stack you can reproduce anywhere.

**Tier:** Advanced  ·  **Lesson handle:** Write a Compose file for an app plus its datastore: define both services, wire them on the implicit network with healthcheck-gated startup, persist the datastore on a named volume, and bring the whole stack up and down with single commands.

---

## Intuition

Imagine you are setting up a restaurant kitchen for the first time. You need a grill station, a prep station, a fridge, and a dishwasher. You *could* assemble each station by reading the manual out loud to a helper one step at a time — "plug this in, connect that hose, set temperature to X." That is what writing a chain of `docker run` commands feels like. It works, but it is tedious, error-prone, and impossible to hand to someone else without writing a small novel of instructions.

Compose is the kitchen blueprint. One document that says: here are the stations, here is how they connect, here is where the cold storage lives, and here is the order in which things come online. You hand it to anyone, they run one command, and the kitchen assembles itself identically every time.

More concretely: a modern web app rarely runs as a single container. It is an application server talking to a database, maybe a cache in front of that, maybe a background worker pulling from a queue. Each component is a separate container. Without Compose, you start them by hand in the right order, remember to put them on the same network, remember to pass the right environment variables, remember to mount the right volume for the database. You forget one thing and everything breaks silently. With Compose, all of that intent lives in one `docker-compose.yml` file that you commit alongside your code.

The mental shift: a Compose file is not a script that *does* things sequentially. It is a *declaration* of a desired state. You describe what you want — these services, this network, this volume — and Compose figures out what to create or update to get there. This is the same declarative mindset you will encounter again in Kubernetes and every other orchestrator.

---

## What's actually happening

### The Compose file is a schema, not a script

A `docker-compose.yml` (or `compose.yml` — current tooling accepts both) is a YAML document that describes four top-level kinds of things:

- **services** — each service maps to one or more running containers. A service specifies its image (or build context), environment variables, port mappings, volume mounts, and dependencies.
- **volumes** — named storage units that exist independently of any container's lifecycle.
- **networks** — virtual networks containers are attached to.
- **configs / secrets** — externalized configuration blobs (more relevant in Swarm mode, but the primitives exist here too).

When you run `docker compose up`, Compose reads this file, computes what already exists (from a previous `up`), and applies only the delta. Running `up` twice is safe — it does not double-create anything.

### The default network

Every Compose project automatically gets a single user-defined bridge network named `<project>_default`, where `<project>` is derived from your directory name (or overridden with the `-p` flag). Every service defined in the file is attached to this network unless you explicitly configure otherwise.

This matters for one practical reason: **service-name DNS**. On a user-defined bridge network, Docker's embedded DNS resolver makes each container reachable at the name of its Compose service. If you define a service named `db`, every other container in the same Compose project can reach it at the hostname `db`. No IP addresses. No discovery service. This is the single biggest ergonomic win Compose provides over naked `docker run`.

### depends_on controls start order, not readiness

This is the most commonly misunderstood part of Compose, so it deserves its own sub-section.

When you write:

```yaml
services:
  app:
    depends_on:
      - db
```

Compose ensures that the `db` container is *started* before `app`. That means the `db` process has been launched. It does **not** mean:

- the database has finished initializing its data directory
- the database is accepting connections
- the database has loaded your schema
- the database is healthy in any meaningful sense

It just means the process started. For many datastores, initialization takes several seconds after the process starts. If your application tries to connect the moment it boots, it will fail.

The fix is **healthchecks**. A healthcheck is a command Compose (or Docker) runs repeatedly inside the container to probe whether it is genuinely ready. When you combine `depends_on` with a `condition: service_healthy`, Compose will wait until the dependency reports a healthy status before starting the dependent service. This is the correct way to express "wait until the database is ready."

```yaml
services:
  app:
    depends_on:
      db:
        condition: service_healthy
  db:
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "postgres"]
      interval: 5s
      timeout: 3s
      retries: 5
```

```mermaid
sequenceDiagram
    participant Compose
    participant DB as db container
    participant App as app container
    Compose->>DB: start container
    loop until healthy
        Compose->>DB: run healthcheck (pg_isready)
        DB-->>Compose: unhealthy
    end
    DB-->>Compose: healthy
    Compose->>App: start container
```

*`condition: service_healthy` is what turns "started" into "actually gates on this."*

Three conditions exist in current Compose:
- `service_started` — the default; just wait for the container to start
- `service_healthy` — wait until the healthcheck reports healthy
- `service_completed_successfully` — wait until the container exits with code 0 (useful for database migration jobs)

### Named volumes and data persistence

By default, a container's writable layer is ephemeral: it disappears when the container is removed. For a database, that means every `docker compose down` followed by `up` starts with a blank slate — all your data is gone.

Named volumes solve this. You declare a volume at the top level of the Compose file:

```yaml
volumes:
  postgres_data:
```

And mount it into the database service:

```yaml
services:
  db:
    volumes:
      - postgres_data:/var/lib/postgresql/data
```

The named volume `postgres_data` is managed by Docker, not by your container. It survives `docker compose down`. It is only removed when you explicitly pass `--volumes` to `down`, or run `docker volume rm`. This means your development database persists across restarts, which is what you almost always want.

### Environment variables and .env files

Hardcoding credentials in a Compose file is a bad habit. Compose supports two cleaner patterns:

**Variable substitution:** Reference shell variables or `.env` file values with `${VAR_NAME}` syntax. Compose automatically reads a `.env` file in the same directory as the Compose file.

```yaml
services:
  db:
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
```

Your `.env` file:
```
DB_PASSWORD=supersecret
```

The `.env` file should be in `.gitignore`. It is for local development values only.

**env_file directive:** You can also point a service at one or more files of `KEY=VALUE` pairs:

```yaml
services:
  app:
    env_file:
      - .env
      - .env.local
```

Both patterns are common. The distinction is that `environment:` with substitution gives you per-variable control and lets you mix in literal values alongside substituted ones, while `env_file:` is a blunt "load everything from this file."

### `compose up`, `down`, and `logs`

The everyday command set is small:

| Command | What it does |
|---|---|
| `docker compose up` | Create and start the entire stack. Follows logs. |
| `docker compose up -d` | Same, but detached — returns you to the shell. |
| `docker compose down` | Stop and remove containers and the default network. Volumes survive. |
| `docker compose down --volumes` | Same, but also removes named volumes. Destructive. |
| `docker compose logs -f` | Tail logs from all services. |
| `docker compose logs -f app` | Tail logs from the `app` service only. |
| `docker compose ps` | Show running services and their status. |
| `docker compose exec app sh` | Open a shell in the running `app` container. |
| `docker compose build` | Rebuild images for services that use `build:`. |
| `docker compose pull` | Pull fresh images for services that use `image:`. |

One subtlety: `docker compose down` does **not** remove volumes unless you pass `--volumes`. This is intentional and protective. If you want a truly clean slate — no data, no state — always add `--volumes`.

---

## The workflow (copy this)

1. **Identify your services.** List every process your app needs: the application itself, the database, a cache, a worker, etc. Each becomes one Compose service.

2. **Decide what persists.** Which services have state that must survive container restarts? Those get named volumes.

3. **Author the Compose file.** Start with services, then add volumes and any explicit network declarations at the bottom. Declare healthchecks on stateful services before wiring `depends_on` conditions.

4. **Extract secrets into .env.** Replace any hardcoded passwords or tokens with `${VAR}` references. Create a `.env` file for local values and add it to `.gitignore`. Commit a `.env.example` with placeholder values so teammates know what variables are required.

5. **Bring the stack up.** Run `docker compose up` (without `-d` the first time so you can watch startup logs). Verify that all services reach the running state and that the app can actually talk to the database.

6. **Test teardown and re-creation.** Run `docker compose down`, then `docker compose up` again. Confirm that data in named volumes survived.

7. **Verify full wipe works.** Run `docker compose down --volumes` and `up` again. Confirm the application initializes cleanly against an empty datastore.

8. **Commit the Compose file and .env.example.** The Compose file is infrastructure-as-code. It belongs in version control alongside your application code.

---

## Produce the artifact

Below is a complete, annotated Compose file for a web application backed by PostgreSQL. Read every comment — each one explains a decision, not just the syntax.

```yaml
# docker-compose.yml
#
# Stack: FastAPI app (built locally) + PostgreSQL datastore
# Run:   docker compose up
# Stop:  docker compose down          (data survives)
# Wipe:  docker compose down --volumes (data gone)

services:

  # ------------------------------------------------------------------
  # app — the application server
  # ------------------------------------------------------------------
  app:
    # Build from the Dockerfile in the current directory.
    # Use 'image: myregistry/myapp:latest' if pulling a pre-built image.
    build: .

    # Publish container port 8000 on host port 8000.
    # Format: "host_port:container_port"
    ports:
      - "8000:8000"

    # Inject runtime configuration as environment variables.
    # Values referencing ${...} are read from the .env file or the shell.
    environment:
      DATABASE_URL: postgresql://appuser:${DB_PASSWORD}@db:5432/appdb
      LOG_LEVEL: info

    # Alternatively, load from a file:
    # env_file:
    #   - .env

    # Mount local source code into the container for hot-reload during development.
    # REMOVE this in production — you want the image to be self-contained.
    volumes:
      - ./src:/app/src

    # Do not start app until db is healthy.
    # 'service_healthy' requires a healthcheck on the dependency.
    depends_on:
      db:
        condition: service_healthy

    # Restart the container if it crashes.
    # 'unless-stopped' is a reasonable default for development.
    restart: unless-stopped

  # ------------------------------------------------------------------
  # db — PostgreSQL datastore
  # ------------------------------------------------------------------
  db:
    # Pin to a specific minor version so builds are reproducible.
    # Check hub.docker.com/_/postgres for current versions.
    image: postgres:16-alpine

    # Credentials and initial database are set via environment variables.
    # These are PostgreSQL-specific; consult the image documentation.
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: appdb

    # Mount a named volume at the path PostgreSQL uses to store data.
    # The volume is declared at the bottom of this file.
    volumes:
      - postgres_data:/var/lib/postgresql/data

    # Healthcheck: probe the database with pg_isready.
    # Docker will mark the container healthy only once this succeeds.
    # 'app' will not start until this condition is met.
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "appuser", "-d", "appdb"]
      interval: 5s       # How often to run the check
      timeout: 3s        # How long to wait for a response
      retries: 5         # How many consecutive failures before unhealthy
      start_period: 10s  # Grace period after start before failures count

    # Only expose 5432 inside the Compose network.
    # Do NOT publish to the host unless you specifically need external access.
    expose:
      - "5432"

    restart: unless-stopped

# ------------------------------------------------------------------
# Named volumes — declared here so Docker manages their lifecycle.
# ------------------------------------------------------------------
volumes:
  postgres_data:
    # No options needed for a basic named volume.
    # Docker stores it in its own managed area on the host.
```

And the companion `.env` file (never commit this — commit `.env.example` instead):

```bash
# .env  — local development secrets, not committed to git
DB_PASSWORD=localdevpassword
```

```bash
# .env.example  — committed to git; tells teammates what to fill in
DB_PASSWORD=your_database_password_here
```

To run the full stack:

```bash
# First time (or after a --volumes wipe)
docker compose up

# Every other time (detached, running in background)
docker compose up -d

# Watch logs from all services
docker compose logs -f

# Watch logs from just the app
docker compose logs -f app

# Open a psql shell in the running db container
docker compose exec db psql -U appuser -d appdb

# Tear down (data survives in postgres_data volume)
docker compose down

# Tear down and delete all data
docker compose down --volumes
```

---

## Pitfalls

### 1. Trusting depends_on without healthchecks

**Symptom:** The app container starts, immediately tries to connect to the database, gets "connection refused," crashes, and the whole stack comes up broken.

**Why:** `depends_on` without a condition only guarantees the database *process* started. PostgreSQL takes several seconds to initialize its data directory on first boot. Your app is faster than that.

**Fix:** Add a `healthcheck` block to the database service and use `condition: service_healthy` in the app's `depends_on`. The app will wait until PostgreSQL is genuinely accepting connections.

**Bonus fix:** Even with healthchecks, write your application startup to retry database connections with exponential backoff. Compose healthchecks are a startup-ordering tool; your app should tolerate transient connectivity blips at any point during its lifecycle.

---

### 2. Publishing the database port to the host unintentionally

**Symptom:** Your local PostgreSQL port is exposed on `0.0.0.0:5432`, accessible from any machine on the network.

**Why:** There is a difference between `expose` and `ports`:
- `expose: ["5432"]` — makes the port reachable *inside the Compose network only*. Other services can connect. The host cannot.
- `ports: ["5432:5432"]` — publishes the port to the host interface. Anyone who can reach your machine can reach the database.

**Fix:** Use `expose` for the database service. Only publish with `ports` if you have a specific reason to reach the database from outside Docker (for example, to connect a GUI client like DBeaver or TablePlus from your host). When you do publish, bind to `127.0.0.1` for local-only access: `ports: ["127.0.0.1:5432:5432"]`.

---

### 3. Forgetting that `docker compose down` leaves volumes intact — and being surprised

**Symptom (version A):** You run `down` and `up` and your data is gone. You thought named volumes would survive.

Actually, data *does* survive a plain `down`. The surprise usually goes the other way:

**Symptom (version B):** You run `down --volumes` thinking you are just cleaning up containers, and you delete a volume that had weeks of local development data.

**Fix:** Understand the three levels of teardown:
- `down` — removes containers and the default network. Volumes survive.
- `down --volumes` — removes containers, networks, *and* named volumes. Destructive and irreversible.
- `docker volume rm postgres_data` — removes a specific volume by name.

Be deliberate. If you want to preserve data, use plain `down`. If you want a true clean slate, use `down --volumes` — and know that you are intentionally wiping persistent state.

---

### 4. Hot-reload mounts left in for production

**Symptom:** Your production image works locally but ships with `node_modules` or `src` mounted from the host, or the mount silently fails in CI, causing mysterious runtime errors.

**Why:** The `volumes: - ./src:/app/src` pattern used for local hot-reload ties the container to a path on the host filesystem. In CI, staging, or production there is no matching host path. At best the mount silently shadows the code you built into the image. At worst the container crashes.

**Fix:** Compose supports multiple override files. Keep a base `compose.yml` without host mounts, and a `compose.override.yml` (which Compose automatically merges when present) that adds the development volume mount. Developers get the hot-reload experience; production-like environments use only the base file.

```yaml
# compose.override.yml — development only, do not use in CI/prod
services:
  app:
    volumes:
      - ./src:/app/src
```

---

### 5. Not pinning image versions

**Symptom:** `docker compose up` works fine on your machine, fails with a mysterious error two weeks later on a colleague's machine, because the `latest` tag of the base image changed.

**Fix:** Pin to a specific tag in `image:`. Use `postgres:16-alpine`, not `postgres:latest`. Verify the exact current tag on Docker Hub and check it into the Compose file. Unpin intentionally when you want to upgrade, then re-pin.

---

### 6. Secrets in the Compose file itself

**Symptom:** You grep your git history and find database passwords committed in plain text inside `docker-compose.yml`.

**Fix:** Never put secret values directly in the Compose file. Always use `${VAR}` substitution with a `.env` file that is `.gitignore`d. For production workloads, go further: use Docker secrets (Swarm) or your orchestrator's secret management system. The Compose file should be safe to commit. The `.env` file should never be.

---

### 7. The project name collision

**Symptom:** You run `docker compose up` in two different directories that happen to have the same directory name. Networks and volumes conflict, containers overwrite each other.

**Why:** Compose derives the project name from the parent directory by default. Two projects in directories both named `app` will share the project name `app`, and their resources will collide.

**Fix:** Set the project name explicitly with the `-p` flag or the `COMPOSE_PROJECT_NAME` environment variable in the `.env` file:

```bash
COMPOSE_PROJECT_NAME=myapp-backend
```

Or at invocation time:

```bash
docker compose -p myapp-backend up
```

---

## Terms used

**Compose file (`docker-compose.yml` / `compose.yml`):** A YAML document describing a multi-container application as a set of services, volumes, and networks. The canonical input to the `docker compose` CLI.

**Service:** A named unit in a Compose file that maps to one container (or multiple replicas in Swarm mode). A service specifies the image, build context, environment, ports, volumes, and dependencies for that component.

**Project:** The logical grouping Compose creates for all resources (containers, networks, volumes) that belong to a single Compose file invocation. Named after the directory by default.

**Default network:** The user-defined bridge network Compose automatically creates for every project, named `<project>_default`. All services in the project are attached to it and can reach each other by service name.

**Service-name DNS:** The resolution of a service's name to its container IP address inside the Compose network. Allows containers to connect to `db:5432` rather than needing to know an IP address.

**depends_on:** A Compose directive that controls the startup order of services. Without a condition, it only guarantees the dependency *started*, not that it is *ready*. Use with `condition: service_healthy` for proper readiness gating.

**Healthcheck:** A command Docker runs periodically inside a container to determine whether it is healthy. Defined with `test`, `interval`, `timeout`, `retries`, and `start_period`. Compose uses health status to gate `service_healthy` dependencies.

**Named volume:** A Docker-managed storage unit with a name that persists independently of any container. Declared under `volumes:` in a Compose file and mounted into services. Survives `docker compose down`; removed by `docker compose down --volumes`.

**expose:** A Compose (and Dockerfile) directive that documents which ports a container listens on, making them reachable inside the Compose network but *not* on the host.

**ports:** A Compose directive that publishes a container port to the host, making it reachable from outside Docker.

**Variable substitution:** The use of `${VARIABLE_NAME}` in a Compose file to inject values from the environment or a `.env` file. Keeps secrets out of version-controlled files.

**`.env` file:** A file of `KEY=VALUE` pairs in the same directory as the Compose file. Compose reads it automatically. Should be in `.gitignore`. A `.env.example` with placeholder values should be committed instead.

**`compose up`:** The command that creates and starts all services defined in the Compose file, applying only the delta from the current state.

**`compose down`:** The command that stops and removes containers and the default network. Named volumes survive unless `--volumes` is passed.

**`compose.override.yml`:** An optional second Compose file that Compose automatically merges with the base file. Conventionally used to add development-only configuration (hot-reload mounts, exposed ports) without modifying the base file.

---

## Going deeper

You have declared a working multi-service stack, wired healthcheck-gated startup, persisted your datastore, and learned where `depends_on` stops and application-level retry logic must begin. That is the complete Compose mental model for local development.

The natural next question is: what happens when the container *is* running but something goes wrong during its lifetime? A `SIGTERM` arrives because a deploy is rolling out, a scale-down is happening, or the orchestrator is evicting the pod. Does your process handle it gracefully, finish in-flight work, and exit cleanly — or does it die mid-request and leave data in an inconsistent state?

That is the subject of rung 9: **Lifecycle, Signals, and PID 1** — where "it runs" becomes "it runs correctly under an orchestrator," and you learn why `exec` form, init processes, and SIGTERM handlers are not optional in production.
