Docker. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/high-level-lesson.md)
5. [Images Vs Containers](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/lessons/L01-images-vs-containers.md)
6. [First Dockerfile](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/lessons/L02-first-dockerfile.md)
7. [Layers And Caching](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/lessons/L03-layers-and-caching.md)
8. [Build Context And Dockerignore](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/lessons/L04-build-context-and-dockerignore.md)
9. [Multi Stage Builds](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/lessons/L05-multi-stage-builds.md)
10. [Image Size And Security](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/lessons/L06-image-size-and-security.md)
11. [Volumes And Networking](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/lessons/L07-volumes-and-networking.md)
12. [Docker Compose](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/lessons/L08-docker-compose.md)
13. [Lifecycle Signals Pid1](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/lessons/L09-lifecycle-signals-pid1.md)
14. [Registries And Orchestration](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/lessons/L10-registries-and-orchestration.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/docker/dictionary.md)


Part 1. Index.

Docker, Containers.
From "I ran a container" to "I write production grade images and reason about the runtime."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: images vs containers
L02: first dockerfile
L03: layers and caching
L04: build context and dockerignore
L05: multi stage builds
L06: image size and security
L07: volumes and networking
L08: docker compose
L09: lifecycle signals pid1
L10: registries and orchestration


Part 2. Rubric.

Docker, Containers: 1, 10 Self Assessment Rubric.

Docker rewards you at every level, you can ship something useful after a weekend, and still find depth a year later. This rubric is a diagnostic, not a gatekeeping tool. Be honest: if you can't do the thing described at a level, that's your current ceiling, and that's fine. The goal is to know exactly where to study next.

Each level names one concrete capability anchor, something you can actually do or explain, not just a vague familiarity claim.

How to use this: Find the highest level where you'd pass a live whiteboard or hands on test without looking anything up. That's your honest score. The level above it is where to study next. Verify any specific version numbers, flag names, or behavioral details against current Docker documentation, defaults and behaviors evolve between major releases.


Part 3. Concepts.

Docker, Containers: The CONCEPTS Ladder.

Docker is the standard toolchain for packaging software into self contained units that run the same way everywhere, on your laptop, a colleague's machine, or a cloud server. A container bundles the app, its runtime, and its dependencies into a single artifact you can ship and run in isolation. This ladder walks you from zero to production grade fluency in ten rungs, each building on the last. Work through them in order; skipping ahead tends to leave conceptual gaps that surface at the worst times.

Rung 1, Beginner Images vs. Containers: The Mental Model.

Cluster: What a container actually is (an isolated process, not a VM); the image as an immutable read only template vs. the container as a running instance with a thin writable layer on top; the registry pull run loop; how, ps, images, stop, and rm map to those concepts; the difference between an image, a container, and a tag.

An image is a frozen, read only snapshot of a filesystem and metadata, nothing runs from it directly. A container is what happens when Docker takes that snapshot, adds a thin writable layer on top, and starts a process inside the resulting isolated environment; it is an ordinary OS process with namespaced resources, not a virtual machine. When you and a container, that writable layer disappears, but the underlying image stays in your local image store exactly as it was. A tag is just a human readable pointer to a specific image version; the same image can carry many tags, and latest is a tag like any other.

Handle: Pull a public image, run it interactively and detached, list running vs. stopped containers, then stop and remove the container while keeping the image, and explain in one paragraph why the image survived but the container's filesystem changes did not.

Rung 2, Beginner Your First Dockerfile.

Cluster: Authoring a Dockerfile from a base image; the core instructions FROM, RUN, COPY, WORKDIR, ENV, EXPOSE, CMD; building with; tagging and the implicit latest tag; running your own image; the difference between build time and run time. Reading the build output as a sequence of steps.

A Dockerfile is a script that describes how to assemble an image layer by layer, starting from a base image declared with FROM. Instructions like RUN execute commands during the build (install packages, compile code), while COPY brings files in from the host; CMD describes what runs when a container starts, that is a run time concern, not a build time one. Building with names the resulting image and emits numbered step output that corresponds one to one with your instructions. EXPOSE is documentation, it does not publish a port; that happens at.

Handle: Write a Dockerfile that packages a small app (e.g., a one file web server), build it with a meaningful tag, run it, and reach the app from the host, then change one source line, rebuild, and observe which steps re run.

Rung 3, Novice Layers and the Build Cache.

Cluster: Each instruction creates a layer; layers are content addressed and stacked via a union filesystem; the build cache and how it invalidates (a changed instruction busts every layer after it); instruction ordering for cache efficiency (copy dependency manifests and install before copying source); CMD vs ENTRYPOINT and exec vs shell form; 's role in what the cache and context see.

Every RUN, COPY, and ADD instruction in a Dockerfile produces an immutable layer; Docker stacks these with a union filesystem so the running container sees a single merged view. The build cache key for each layer is a hash of the instruction and its inputs, change anything (including a source file that picks up) and every layer from that point on is invalidated and rebuilt from scratch. The classic efficiency trick is to copy your dependency manifest first, run the install, then copy your source: a source only edit now reuses the expensive install layer from cache. ENTRYPOINT sets the fixed executable and CMD provides its default arguments; prefer exec form  over shell form so signals reach your process directly.

Handle: Reorder a Dockerfile so that dependency installation is cached independently of source changes, then prove it: time a rebuild after a source only edit and show that the dependency install layer was reused from cache.

Rung 4, Novice The Build Context and.dockerignore.

Cluster: What the build context is and how the entire context is sent to the daemon/builder; how a bloated context (node modules, large artifacts) slows builds and can leak secrets into images; writing an effective; the difference between COPY and ADD and why COPY is the default choice; how COPY paths are resolved relative to the context root, not your shell.

When you run, the Docker CLI tars up the entire directory you point at and ships it to the build daemon before a single instruction runs, that is the build context. A large context (gigabytes of node modules, a deep history, or accidentally included files) means slow build starts and potential secret exposure in the final image. uses the same glob syntax as and controls what gets included in that tar; it is not optional on real projects. ADD can unpack archives and fetch remote URLs but those behaviors make its semantics surprising, use COPY for everything unless you specifically need ADD's extras.

Handle: Add a that excludes VCS metadata, local dependency folders, and secrets, then demonstrate the before/after difference in context size and confirm no excluded file landed in the final image.

Rung 5, Intermediate Multi Stage Builds.

Cluster: Separating the build environment from the runtime environment; multiple FROM stages, naming stages with AS, and to pull only the artifacts forward; leaving compilers, dev dependencies, and build tooling behind; targeting a specific stage with; using a fat builder stage and a lean final stage; how this collapses many intermediate layers into a small runtime image.

A multi stage build is a single Dockerfile with more than one FROM instruction; each FROM starts a clean stage and you name it with, etc. The key move is in the final stage, you carry only the compiled output forward and leave behind the compiler, test runners, dev dependencies, and all the intermediate layer churn. The final image only contains layers from the last stage (plus whatever you explicitly copied in), which can reduce image sizes dramatically, from hundreds of megabytes to tens in typical cases. You can also a named stage to get a test or debug image without shipping it to production.

Handle: Convert a single stage image that ships its entire toolchain into a multi stage build whose final image contains only the runtime and the compiled/bundled artifact, and show the resulting image size drop.

Rung 6, Intermediate Minimal, Non Root, Scanned Images.

Cluster: Choosing a minimal base (slim/alpine/distroless tradeoffs and their libc/debugging caveats); running as a non root USER and why root by default is a real risk; dropping unneeded packages and cleaning package manager caches within the same RUN layer; not baking secrets into layers (they persist even if later deleted); pinning base image tags/digests for reproducibility; scanning images for known vulnerabilities and reading the report.

Alpine Linux images are small but use musl libc, which can cause subtle compatibility issues with binaries compiled against glibc; distroless images contain only the language runtime and no shell at all, which minimises attack surface but complicates debugging; slim variants of official images strip documentation and caches while keeping glibc. Regardless of base, always add a USER instruction so the process runs as a non root account, if the container is ever compromised, root in container can still cause serious damage on the host depending on the runtime configuration. Pinning a base image to a specific digest (not just a tag, since tags are mutable) ensures your builds are reproducible across time. Run a vulnerability scanner (tools such as, trivy, or grype, check current docs for exact commands) on every image before shipping, and triage findings into fix now vs. accept with documented reason.

Handle: Harden an image: switch to a minimal pinned base, add a dedicated non root user that the process runs as, ensure no secret is embedded in any layer, run a vulnerability scan, and triage the findings into fix now vs. accept with reason.

Rung 7, Advanced Persistence and Networking.

Cluster: Why container filesystems are ephemeral and how to persist data; named volumes vs. bind mounts vs. tmpfs and when each fits; volume lifecycle and ownership/permission pitfalls (especially under a non root user); the default bridge network vs. user defined bridge networks and built in DNS based service discovery by container name; publishing ports  vs. exposing them; container to container communication on a shared network.

A container's writable layer vanishes when the container is removed, anything you need to survive must live in a volume or bind mount. Named volumes are managed by the Docker daemon and survive container deletion; bind mounts project a host directory into the container, which is handy for development but couples you to host paths. When running as a non root user, volume ownership can trip you up: the directory created by Docker is initially owned by root, and your process may not have write permission, you often need a chown in the entrypoint or a build time fix. On networking, the default bridge network gives containers IP connectivity but no DNS by name; a user defined bridge network adds automatic service discovery so container a can resolve container b by name, which is the right model for multi container setups. Publishing a port with binds the host port, EXPOSE alone does nothing at runtime.

Handle: Run two containers on a user defined network so one resolves the other by name, attach a named volume to persist one service's data across a container recreate, and prove the data survived by destroying and re running the container.

Rung 8, Advanced Multi Container Apps with Compose.

Cluster: Declaring a multi service stack in a Compose file (services, image/build, ports, volumes, networks, environment, depends on); the difference depends on does and doesn't guarantee (start order, not readiness) and why healthchecks matter; /down, the default network Compose creates, and service name DNS; environment files and variable substitution; using Compose for reproducible local development environments.

Docker Compose lets you describe an entire multi service application as a single YAML file and bring it up or down with one command. Each entry under services maps to a container; Compose automatically creates a shared network and gives every service a DNS name equal to its service key, so your app can reach its database at without any manual networking setup. The depends on key controls start order but does not wait for a service to be ready, only a healthcheck on the dependency plus actually gates startup on readiness, which matters for databases that take a moment to accept connections. Environment files  and substitution let you keep secrets and environment specific values out of the Compose file itself.

Handle: Write a Compose file for an app plus its datastore: define both services, wire them on the implicit network with healthcheck gated startup, persist the datastore on a named volume, and bring the whole stack up and down with single commands.

Rung 9, Expert Lifecycle, Signals, and PID 1.

Cluster: The container lifecycle (created, running, paused, stopped, removed) and what each transition does; PID 1 responsibilities and why a normal process as PID 1 doesn't reap zombies or forward signals by default; how sends SIGTERM then SIGKILL after a grace period; writing apps that handle SIGTERM for graceful shutdown; exec vs shell form's effect on signal delivery (the shell wrapper trap); init processes/tini for proper signal forwarding and reaping; restart policies and healthchecks as lifecycle inputs.

Every container has a lifecycle driven by its PID 1, the first process started inside the container. In Unix, PID 1 has special responsibilities: reaping zombie child processes and forwarding signals to children; a typical application binary does neither. When is called, the daemon sends SIGTERM to PID 1 and waits a configurable grace period before sending SIGKILL, if your process ignores SIGTERM (or if it's running as a child of a shell that doesn't forward signals, which is what shell form CMD produces), it gets hard killed and in flight work is lost. The fix is exec form CMD to avoid the shell wrapper, explicit SIGTERM handling in your app, and optionally a tiny init like tini (which Docker can inject via ) to handle reaping properly. Healthchecks and restart policies feed directly into this lifecycle: a failing healthcheck can trigger a restart, which sends the same stop signal.

Handle: Make a container shut down gracefully: ensure the app is PID 1 (or run under an init), handle SIGTERM to drain and exit cleanly within the stop grace period, and demonstrate that an in flight unit of work completes instead of being killed mid flight.

Rung 10, Master Registries and the Path to Orchestration.

Cluster: How registries work (push/pull, repositories, tags, immutable digests, content addressing); tagging strategy for traceable deploys (avoid relying on latest; pin by digest in production); multi architecture images and build once run anywhere via manifest lists; private registries and pull authentication; image provenance/signing concepts; the conceptual leap from single host Docker to an orchestrator (declarative desired state, scheduling, replicas, rolling updates, service discovery, self healing) and where Compose ends and Kubernetes style orchestration begins.

A registry (Docker Hub, GHCR, ECR, your own private instance) stores images as content addressed layers referenced by manifests; a tag is a mutable pointer to a manifest, while a digest  is immutable and identifies an exact image forever. Production deployments should reference images by digest so that a retag or accidental overwrite of latest cannot silently change what's running. Multi architecture manifest lists let a single tag resolve to the right image for the host CPU (amd64, arm64, etc.) without the caller needing to know, buildx handles creating these. Once you have more containers than can sanely run on one host, you need an orchestrator: Kubernetes, Nomad, or similar systems replace single host Docker with a declarative model where you describe desired state (three replicas, rolling update strategy, resource limits) and the control plane continuously reconciles reality toward it. The concepts you've mastered, images, lifecycle, named volumes, user defined networks, healthchecks, all have direct orchestrator counterparts (OCI images, pod lifecycle, PersistentVolumeClaims, Services, liveness/readiness probes), though the abstraction layer shifts: you rarely call directly, and networking is handled by the cluster's CNI plugin rather than bridge networks you configure yourself. Verify current docs for the exact CLI commands and API versions relevant to the registry and orchestrator you're targeting.

Handle: Push a properly tagged image to a registry, reference it by immutable digest, and write a one page architecture note mapping each single host concept you've mastered (image, lifecycle, network, volume, healthcheck) to its orchestrator level counterpart, and where the abstraction changes.


Part 4. High Level Lesson.

Docker, Containers: The Complete Mini Course.

Docker is the standard toolchain for packaging software into self contained units that run the same way everywhere, your laptop, a colleague's machine, a cloud server. A container bundles an app, its runtime, and its dependencies into one artifact you can ship and run in isolation. By the end of this lesson you'll be able to: build and run your own images; write cache efficient, secure, minimal Dockerfiles; persist data and network containers together; declare a whole multi service stack with Compose; make containers shut down gracefully under real operational pressure; and talk fluently about registries, digests, and the conceptual leap from single host Docker to fleet scale orchestration (Kubernetes).

The ten levels build strictly on each other: mental model becomes authoring becomes caching becomes build hygiene becomes image shape becomes hardening becomes state/networking becomes multi service composition becomes lifecycle correctness becomes the road to orchestration. Don't skip, later levels assume the vocabulary of earlier ones.

How to use this lesson: Read it top to bottom once, then use it as a spoken review script, pause after each level and explain the concepts back out loud before moving on. The "Prove it" line at the end of each level is a hands on artifact you can actually go do between conversation turns.

The 10 Level Map.

Level 1, Beginner Images vs. Containers: The Mental Model.

Capability: Given an unfamiliar image, you can pull, run, inspect with ps, stop, and rm it, narrating what's happening to images vs. containers vs. tags the whole time.

Cluster: what a container actually is (an isolated process, not a VM); the image as an immutable read only template vs. the container as a running instance with a thin writable layer on top; the registry pull run loop; how run, ps, images, stop, rm map to those concepts; image vs. container vs. tag.

Teaching.

Think of an image as a recipe and a container as the act of cooking it. The recipe is fixed, sits on a shelf, and doesn't get "used up", you can bake a hundred batches from the same recipe, each independent. An image is a frozen, read only layered filesystem snapshot plus metadata (env vars, default command, exposed ports). It does nothing by itself. A container is what happens when Docker takes that snapshot, adds a thin writable layer on top, and starts a process inside an isolated environment. Crucially, a container is not a VM, there's no hypervisor, no emulated hardware. It's an ordinary Linux process the kernel isolates using two primitives: namespaces (a private view of process IDs, network interfaces, hostname, mounts, the container thinks it's alone on a machine) and cgroups (resource limits, CPU, memory, I/O, so a runaway container can't starve the host). Because there's no hypervisor, containers start in milliseconds and the process is literally visible in the host's own process table.

Under the hood, Docker images are stacks of read only layers merged into one coherent view by a union filesystem (OverlayFS on Linux). When a container starts, Docker mounts those layers read only and adds one more, empty, writable layer on top. Reads fall through to whatever layer owns the file. The first write to a file already in a lower layer triggers copy on write: the storage driver copies that file up into the writable layer, then modifies the copy, the original in the image is never touched. When you a container, only that writable layer is deleted. The image's read only layers, shared by every other container that was ever spun up from it, are completely unaffected. This is why "container state is ephemeral by design", it's the property that makes containers safe to deploy in bulk and throw away without ceremony.

The registry pull run loop is. Images live in up to three places, a registry (Docker Hub by default; private options include ECR, GHCR, self hosted), your local image cache, or as the basis of a running/stopped container. compresses pull+run: if the image isn't cached, Docker pulls it first automatically.

A tag is a mutable, human readable pointer to a specific image manifest. Tags can be reassigned by the image owner at any time; pulling today and next month can yield different bytes. A digest  is the immutable content hash of the manifest, pin to it and you get exactly the same bytes forever. latest is not magic; it's just the tag Docker applies by default when none is specified, and it means "whatever was most recently pushed under that name," not "the newest stable version."

Command vocabulary: fetches an image; lists your local cache; creates+starts a container (pulling first if needed); shows running containers, shows all including stopped ones (a very common beginner trip up, stopped containers don't disappear, they sit there occupying disk until rm'd); sends SIGTERM then SIGKILL after a grace period, transitioning the container to Exited, it does not delete it; permanently deletes a stopped container and its writable layer; deletes an image from the local cache but refuses if any container (even stopped) still references it. on auto deletes the container on exit, handy for one shot use. runs detached (background); gives you an interactive TTY session. publishes a port; without it, nothing outside Docker's internal network can reach the container.

Common pitfalls: confusing (running only) with; assuming deletes the container (it doesn't, use or ); assuming latest is always fresh; trying to rmi an image while a container still references it; writing important data into a container's writable layer and losing it forever on rm (the fix, volumes, comes in Level 7); running everything as root by default (fixed in Level 6); confusing image IDs  with container IDs, use to avoid this; port conflicts when two containers both try to bind the same host port.

Prove it: Pull a public image, run it interactively and detached, list running vs. stopped containers, then stop and remove the container while keeping the image, and explain in one paragraph why the image survived but the container's filesystem changes did not.

Level 2, Beginner Your First Dockerfile.

Capability: Author a working Dockerfile from scratch, build it with, run your own image, and distinguish build time instructions from run time behavior, reading the build output as a sequence of steps.

Cluster: authoring a Dockerfile from a base image; core instructions FROM, RUN, COPY, WORKDIR, ENV, EXPOSE, CMD; building with; tagging and the implicit latest; build time vs. run time; reading build output.

Teaching.

A Dockerfile is a recipe card: a plain text script Docker follows top to bottom, exactly once per build, to produce a finished image. The single most important distinction to internalize here: the Dockerfile is read at build time; the container lives at run time. executes during the build, by the time anyone runs the resulting container, that install already happened and its output is baked into a layer. CMD, by contrast, is a run time concern, it doesn't execute at all during.

The build process: Docker collects the build context (the directory you point it at), reads the Dockerfile top to bottom, executes each instruction as a discrete step, and after each step commits the resulting filesystem state as a new read only layer. At the end all layers stack into the final tagged image. Each layer is identified by a content hash; if Docker has already built an identical layer, it reuses it instead of re executing (the build cache, the full mechanics come in Level 3).

Core instructions, always the first real instruction; declares the base image, the starting filesystem everything else builds on top of., sets the working directory for every subsequent RUN/COPY/CMD/ENTRYPOINT; creates the directory if missing. Prefer this over, shell state doesn't persist across layers anyway., copies files from the build context into the image. Build time only; editing the source file afterward has zero effect on already built images., executes a shell command at build time and commits the result as a layer. Typical uses: installing packages, compiling code., sets an environment variable visible both during later build steps and at container runtime. Never put secrets here, ENV values show up in., metadata only. It documents which port the process listens on; it does not publish or open anything. Actual port publishing happens with at time., the default command run when a container starts. Only the last CMD in a file has effect. Prefer the JSON array exec form  over shell form, this affects signal handling, covered fully in Level 9.

Tagging: names the resulting image myapp with tag. Omit the tag and Docker applies latest automatically, a convention, not a promise of recency. You can apply additional tags later with.

Build output reading: each bracketed line is one instruction; a CACHED marker means Docker reused a prior layer rather than re executing. On a source only edit and rebuild, you'll typically see FROM and WORKDIR cached while re runs, because the content hash for that COPY changed. This output is your primary debugging tool: errors appear inline at the exact step that failed.

Pitfalls: using (non reproducible, pin a specific tag); forgetting and wondering why localhost doesn't respond (EXPOSE does nothing at runtime); running as root by default (deferred to Level 6); shell form CMD wrapping your process in, making the shell PID 1 instead of your app (breaks signal delivery, Level 9 territory); accidentally sweeping in secrets and (fixed properly with in Level 4); expecting a running container to pick up source edits without a rebuild, it won't, the source was baked in; not reading the build output; and naming the file anything other than literally Dockerfile (capital D, no extension) unless you pass.

Prove it: Write a Dockerfile that packages a small app (e.g. a one file web server), build it with a meaningful tag, run it, and reach the app from the host, then change one source line, rebuild, and observe which steps re run.

Level 3, Novice Layers and the Build Cache.

Capability: Predict when the build cache will hit or bust; deliberately order instructions (manifests/installs before source) to maximize reuse; explain CMD vs. ENTRYPOINT and exec vs. shell form; understand how feeds into what the cache sees.

Cluster: each instruction creates a layer; layers are content addressed and stacked via a union filesystem; the build cache and how it invalidates (a changed instruction busts every layer after it); instruction ordering for cache efficiency; CMD vs. ENTRYPOINT and exec vs. shell form; 's role in what the cache and context see.

Teaching.

Picture a stack of transparent acetate sheets: each Dockerfile instruction (FROM, RUN, COPY, ENV, etc.) adds one sheet on top of all previous ones. Once built, each sheet is stored by a content hash. If the next build's instruction and its inputs are identical, Docker reuses the cached sheet outright, no re execution. Change one sheet and every sheet above it must be rebuilt, because their hashes were computed including the hash of the layer below, this is not a bug, it's the only correct behavior for a content addressed chain: layer N+1 was built on top of layer N, so if N changes, N+1's old hash is meaningless.

The cache key for a given instruction is derived from: the instruction text itself; for COPY/ADD, a checksum of the actual bytes being copied (not timestamps, touching a file without changing its content is still a cache hit); and the hash of the parent layer. When Docker hits a cache miss at some instruction, it executes it, stores the new layer, and, critically, marks every subsequent instruction as an automatic miss too, without even checking. This "once busted, always busted for the rest of the build" rule is exactly why instruction ordering is a first class design decision, not bikeshedding.

The single highest leverage move: copy your dependency manifest first, install, then copy source. A naive Dockerfile does then, any source edit anywhere invalidates the layer, which busts the install layer, meaning every single line change re downloads the entire dependency tree. Flip the order: becomes becomes. Now source only edits only bust the final COPY, and the (often 90 second) install layer stays cached indefinitely. This pattern generalizes across ecosystems: go.mod/go.sum +; requirements.txt +; Gemfile.lock +; Cargo.toml/Cargo.lock +.

ENTRYPOINT vs CMD: ENTRYPOINT defines the executable, the fixed thing the container fundamentally is. CMD defines default arguments, replaceable at time. Pattern: + means runs, the executable stays fixed, only the argument changes. Using only CMD means the whole command is replaceable by anything passed to.

Exec form vs. shell form matters enormously and resurfaces heavily in Level 9. Shell form  gets wrapped as, your process becomes a child of the shell, which is PID 1. When Docker sends SIGTERM (on ), it goes to PID 1, the shell, which frequently does not forward it. Exec form  bypasses the shell entirely; your process is PID 1 and receives signals directly. Rule: always use exec form for CMD and ENTRYPOINT. Shell form is fine for RUN (where signal handling is irrelevant) but a trap for the run time instructions. One caveat: exec form does not perform shell variable expansion, $PORT stays literal unless you explicitly reintroduce a shell, at which point think hard about whether you actually need to.

(detailed in Level 4) affects caching too: files that change on every build but aren't excluded (a stray log file, compiled artifacts) bust a cache entry even when your actual application code hasn't changed. A tight produces a stable context hash.

Pitfalls: copying everything before installing (busts cache on every edit); shell form ENTRYPOINT (signal forwarding trap); putting ENV after COPY (unnecessarily busts the copy layer, and some installers need to see ENV before they run); treating CMD as immutable when it's just a default; splitting related RUN commands across multiple layers so a later rm doesn't actually shrink the image (, install, and must be one chained RUN, see Level 6 for why); a stale lockfile causing to fail after the cache correctly busts on a package.json change; overusing as a substitute for correct ordering; and mixing exec/shell forms between ENTRYPOINT and CMD (if ENTRYPOINT is shell form, CMD is silently ignored entirely).

Prove it: Reorder a Dockerfile so dependency installation is cached independently of source changes, then time a rebuild after a source only edit and show the dependency install layer was reused from cache.

Level 4, Novice The Build Context and.

Capability: Understand that sends the entire context to the daemon upfront; write effective files; prefer COPY over ADD; know that COPY paths resolve relative to the context root, not your shell.

Cluster: what the build context is and how it's fully transferred before any instruction runs; how a bloated context slows builds and can leak secrets; writing an effective; COPY vs ADD and why COPY is the default; how COPY paths resolve to the context root, not your shell.

Teaching.

When you run, that trailing dot isn't just "where's the Dockerfile", it tells the Docker CLI to tar up everything rooted at that path and ship the whole bundle to the daemon before a single instruction executes. This is the build context. The daemon can't see your filesystem generally; it only sees what was sent. Every megabyte of node modules, every gigabyte of history, every accidentally included, all of it transfers immediately, unconditionally.

Two concrete consequences: slow builds (a multi hundred MB context re transfers on every single build regardless of what actually changed) and secret leakage (if, credentials.json, or a private key lands in the context and any is broad enough to catch it, that secret is now baked permanently into an image layer, extractable by anyone who pulls the image). The critical detail: the daemon cannot retroactively remove files from the context once received. Even if your Dockerfile never references a file, if it was in the context it was transferred and stored.

sits at the context root, the same directory you pass as the build path, and is read before the directory walk, so excluded files never touch the daemon at all; it's a client side filter. If you specify a different Dockerfile with, is still read from the context root, not wherever the Dockerfile itself lives.

Syntax mirrors closely but isn't identical: blank lines and comments are ignored; a leading re includes a previously excluded pattern; a pattern without a slash matches at any depth ( excludes every log file anywhere); a pattern with a slash is anchored ( doesn't touch ); matches any depth explicitly; a trailing restricts the match to directories only. One quirk: the Dockerfile and itself are always sent regardless of patterns, because the daemon needs the Dockerfile to run the build at all.

COPY vs ADD: both pull files from the context into the image, but ADD has two "extra" behaviors that are mostly traps, it will fetch and auto extract a remote URL (introducing a non reproducible network dependency at build time, and bypassing any cache/ignore protection), and it will silently auto extract local //etc. archives. Use COPY as the default; reserve ADD only when you specifically want that auto extract behavior, and comment why.

COPY source paths are always resolved relative to the context root, never your shell's current directory and never the Dockerfile's own directory. This trips people up in nested project layouts: you cannot use to escape the context root, it's a sealed boundary. If a Dockerfile needs sibling files from outside its own directory, either move the context root higher ( run from the parent) or restructure so everything needed is inside the context.

Modern Docker uses BuildKit by default, which performs lazy context loading, fetching only the files an instruction actually needs rather than transferring everything upfront, making even more impactful, since it lets BuildKit skip large excluded directories entirely.

Pitfalls: with no at all (the most common and most dangerous mistake); putting in the wrong directory relative to the actual context root; forgetting node modules (or venv, target, etc.), reinstalling from the manifest inside the image is the whole point, don't also ship the local copy; secrets in intermediate layers, then later does not remove the secret, because the earlier layer still exists and is still inspectable (the real fix is BuildKit's mount, which exposes a secret to one RUN instruction without ever writing it to a layer); over excluding with aggressive wildcards causing confusing "file not found" COPY failures; using ADD when COPY would do; and forgetting specifically, it's invisible until you check, and there's no build scenario that legitimately needs VCS metadata inside an image (inject a commit SHA via ARG instead if you need it).

Prove it: Add a that excludes VCS metadata, local dependency folders, and secrets, then demonstrate the before/after difference in context size and confirm no excluded file landed in the final image.

Level 5, Intermediate Multi Stage Builds.

Capability: Routinely write Dockerfiles with multiple FROM stages, name them with AS, and use to pull only compiled artifacts into a lean final image, leaving the compiler and dev tooling behind. Target a specific stage with for debugging.

Cluster: separating the build environment from the runtime environment; multiple FROM stages, naming with AS; leaving compilers/dev deps/tooling behind; targeting a stage with; a fat builder stage and a lean final stage; how this collapses many intermediate layers into a small runtime image.

Teaching.

Imagine baking a wedding cake: you need industrial mixers, specialty pans, bags of flour, a whole kitchen, but the guest only wants the cake, not the kitchen crated up alongside it. A single stage Docker build ships the entire kitchen with the dessert. Multi stage builds let you use the kitchen fully, then slide just the cake into a small box for delivery.

The mechanism: a Dockerfile can have more than one FROM instruction, and every FROM starts a completely fresh stage with its own layer stack, nothing carries forward automatically. You name each stage with, then in a later stage pull specific artifacts across with. Only those exact bytes land in the current stage; the 800MB compiler toolchain that produced them stays behind entirely. can even reference an external image, not just a stage in the same file (e.g. pulling CA certificates from a public Alpine image).

Why this collapses image size: the final image's layer graph contains only the layers built from the last FROM (or the ed one) plus that stage's own base image layers. The build cache on the host still retains the builder stage's layers, so incremental rebuilds stay fast, Docker doesn't re run if manifests are unchanged, but when you push the tagged final image, only the runtime stage's layers travel over the wire. BuildKit adds two further optimizations: it only builds stages the target actually depends on (an unused auxiliary test stage is never executed), and it can parallelize independent stages that share no dependency.

is the extreme case, Docker's genuinely empty base, zero packages, zero shell. It works beautifully for statically linked binaries (classically Go, compiled with so there's no libc dependency at all), the entire final image can be a single 10MB file versus several hundred MB for the single stage version, an order of magnitude reduction that's completely typical. The catch: scratch has no shell (sh, bash, ls don't exist), so you can't into it for debugging and any binary calling getpwuid or reading will crash. For non Go languages, or when you need any runtime dependency at all, use alpine or distroless instead (Level 6 covers these tradeoffs).

stops the build after a named stage and tags that intermediate image, useful for running tests inside the full builder environment (, then ) before promoting the actual final image only if tests pass. Both builds reuse the same cache, so you don't pay to reinstall dependencies twice.

The pattern generalizes cleanly: for Node, a deps stage installs production only dependencies, a builder stage installs everything and runs the bundler, and a runtime stage copies only the production node modules and compiled output forward, devDependencies (TypeScript, ESLint, test runners) never touch the shipped image. For Python, concentrates packages so a single grabs them all.

Pitfalls: forgetting scratch has no shell (breaks shell form CMD and interactive debugging, fix by ensuring for Go, or using alpine/distroless for everything else); copying the wrong path with (be explicit, copying an entire directory tree when you meant one binary); shipping build secrets baked into an intermediate stage even though the final image doesn't include those layers, if you push anywhere, or the secret sits in the host build cache, it's still exposed (use BuildKit secret mounts); repeating the Level 3 cache ordering mistake inside a multi stage file (source before manifest); referencing stages by numeric index instead of name (fragile, inserting a new stage silently shifts every index); underusing as a first class CI pattern rather than only a debug convenience; and, for Node specifically, forgetting that node modules built in a glibc (Debian) builder can crash if copied into a musl (Alpine) runtime, native modules need matching OS families, or an explicit in the runtime stage.

Prove it: Convert a single stage image that ships its entire toolchain into a multi stage build whose final image contains only the runtime and the compiled/bundled artifact, and show the resulting image size drop.

Level 6, Intermediate Minimal, Non Root, Scanned Images.

Capability: Make deliberate base image choices, run as a non root USER, clean package caches within the same RUN layer, never bake secrets into any layer, pin base images by tag or digest, and run + interpret a vulnerability scan.

Cluster: minimal base tradeoffs (slim/alpine/distroless and their libc/debugging caveats); non root USER; dropping packages and cleaning caches in the same layer; never baking secrets (they persist even if deleted later); pinning tags/digests for reproducibility; scanning for known vulnerabilities and reading the report.

Teaching.

Picture two apartments: a fully furnished show flat with a junk drawer full of tools and a master key, versus a move in clean studio with a bed, a chair, a kettle. Every package, shell binary, and credential in your image is a tool a compromised process (or its attacker) can pick up. This lesson is about deliberately building the studio.

Surface area is the guiding concept: every installed package is a potential CVE. A typical based image can carry thousands of packages you'll never use, each with its own vulnerability history. Fewer packages shipped means fewer CVEs that can ever apply.

Layers are permanent, you learned this in Level 3, and here it becomes a hard security constraint: a file added in one layer and removed in a later layer still exists in the earlier layer, present in the final image and readable via or. You cannot fix a secret leak by ing it afterward, it's already permanently embedded. The only fixes are never adding it in the first place, or (rarely worth it) squashing the image.

Non root matters concretely, not cosmetically. If there's no USER instruction, the process runs as UID 0, full root inside the container namespace. Certain kernel vulnerabilities, container runtime misconfigurations, and volume escape techniques are only exploitable by a process that is already root; a non root process is a dead end for those specific attacks. Running as a dedicated non root UID (typically above 10000) is real defense in depth.

Base image tradeoffs, concretely:
Debian slim, has apt, bash, standard POSIX tools; easiest to debug and extend; still more packages than the alternatives below.
Alpine, musl libc + busybox, extremely small ( 5MB base). Compiled binaries assuming glibc behavior (many Python native extensions) can fail or misbehave. Historically fewer CVEs in the base OS, though the gap with Debian slim has narrowed.
Distroless (Google's, Chainguard's ), no shell, no package manager, only the language runtime and its direct dependencies. Dramatically smaller attack surface. The tradeoff: no into a running container for interactive debugging, since there's no shell, production benefit, debugging cost (pair with a separate debug variant image if needed).
Scratch, the fully empty base from Level 5; works only for statically compiled binaries.

Pinning: is a mutable tag, the maintainer can push new content under that name tomorrow, silently changing your next build. A digest pin  references an exact immutable manifest forever; builds using it are bit for bit reproducible from the base forward, and updates become an explicit, auditable, deliberate action rather than something that happens to you. A common middle ground: digest pin in CI/release pipelines, allow mutable tags in local dev Dockerfiles where iteration speed matters more.

Vulnerability scanning: a scanner (Trivy, Grype, Docker Scout, Snyk are the common ones at time of writing, verify current tooling) ingests an image's package database and cross references it against CVE databases (NVD, Debian Security, Alpine secdb), producing severity rated findings with, crucially, whether a fix is already available. Triage: a CRITICAL with a fix available is a ship blocker; a CRITICAL with no fix yet requires a documented accept with reason and review date decision, not silent dismissal; and reason about whether a flagged package is even reachable by your application, the scanner can't always know that, you can.

Practical hardening steps: switch the final stage's FROM to a minimal variant; retrieve and pin the digest; install and clean package caches in one chained RUN (, Debian, Alpine) so the cache never persists to a separate layer; create a non root user and USER into it before the final CMD/ENTRYPOINT (groupadd/useradd on Debian, addgroup/adduser on Alpine; distroless images pre declare their user, check the image docs); audit for secrets with a targeted grep across the Dockerfile and any copied /config files, and move anything sensitive to runtime environment variables or a BuildKit mount; and finally build, scan, and triage.

Pitfalls: cleaning the package cache in a separate RUN (doesn't work, the earlier layer still has it); secrets passed as build ARGs (they appear in even without an ENV, use instead); assuming Alpine is always smaller and safer, apps with heavy native extensions (numpy, cryptography, psycopg2) often need a C compiler on Alpine to build from source, which can make the resulting image larger than a slim Debian image using a prebuilt glibc wheel, benchmark both; putting USER before you still need root for setup (subsequent RUNs will fail with permission errors, USER should be a line in the sand, everything above it is setup, everything below is the app's context); COPY without leaving files root owned so a non root process can't write logs/uploads/SQLite files at runtime ( fixes this in the same layer, no extra chown layer needed); dismissing scanner output as noise, filter immediately to with a fix available, that's your real queue; and forgetting to enforce digest pinning in CI even though your Dockerfile has one, add a lint step that fails on a bare tag in FROM.

Prove it: Harden an image, switch to a minimal pinned base, add a dedicated non root user, ensure no secret is embedded in any layer, run a vulnerability scan, and triage the findings into fix now vs. accept with reason.

Level 7, Advanced Persistence and Networking.

Capability: Explain why container filesystems are ephemeral and choose the right persistence mechanism; know why user defined bridge networks give DNS by name while the default bridge doesn't; distinguish publishing a port from merely exposing it.

Cluster: why container filesystems are ephemeral and how to persist data; named volumes vs. bind mounts vs. tmpfs and when each fits; volume ownership/permission pitfalls under a non root user; default bridge vs. user defined bridge and DNS based service discovery; publishing ports vs. exposing them; container to container communication on a shared network.

Teaching.

A hotel room resets on checkout, that's a container's writable layer by default: one writable scratch layer on top of the read only image, gone the instant runs. Two additions fix real applications: a safe deposit box in the lobby (a named volume, persists independent of any container's lifecycle) and an internal phone system where you dial by room name, not number (a user defined bridge network with built in DNS, resolve containers by name, not by IP that changes on every restart). Every production system needs both.

Mechanically, mounts punch through the union filesystem stack from Levels 1 and 3: for a specific path inside the container, Docker bypasses the layered copy on write entirely and reads/writes directly to a host side (or Docker managed) location. The container's lifecycle then has zero effect on that specific path's data.

Three kinds of mounts, with distinct use cases:
Named volume, lives under Docker's own storage root, managed entirely by the daemon. Survives container removal, is backup friendly, and is the right default for databases and any persistent app state.
Bind mount, maps an arbitrary host path directly into the container. Great for local development (edit on the host, see it instantly inside the container) but couples you to a specific host directory layout and creates ownership friction with non root users.
tmpfs, RAM only, never touches disk, gone the moment the container stops. Right for scratch space or sensitive temporary data that must never be written to disk.

Networking: every container defaults onto the bridge network (docker0), which gives IP connectivity but no DNS, containers can only reach each other by IP, and IPs are assigned dynamically, so they can change on restart, making hardcoded addresses fragile. A user defined bridge network  enables Docker's embedded DNS for that network: every container is registered by its (or ), and any sibling container can open a connection to and have it resolve correctly, even across restarts. This DNS is scoped per network, a container on network A cannot resolve names on network B, which is itself a security boundary: you explicitly opt a container into a network to grant it visibility.

Publishing vs. exposing is a distinction that trips people up constantly: EXPOSE in a Dockerfile (or at runtime) is pure documentation, it does nothing at the network level. (publish) actually opens a host network interface port and forwards traffic in. Within a user defined network, all ports are reachable between containers without publishing anything, if your web container needs to talk to your database on 5432, you never publish 5432 to the host at all; you just put both on the same user defined network. Publishing the database port to the host anyway is a security mistake, it makes the database reachable from outside the machine entirely. You publish only when something outside Docker, a browser, a developer's local client, a load balancer, needs to reach the service.

Volume ownership under non root is the classic advanced pitfall: Docker creates fresh named volumes root owned by default. If your process (from Level 6's non root hardening) tries writing to that mount point, it gets. Two clean fixes: (1) volume initialization from the image, if the image already has the mount point directory chown'd to your app user before the volume is first mounted there, Docker copies that ownership into the freshly created volume; (2) an entrypoint script that chowns at startup, running briefly as root then execing (never plain calling) into the real process as the app user, this handles pre existing volumes or restored backups that the image init approach can't reach.

Pitfalls: writing important data with no volume attached and losing it on rm (always mount a volume at whatever path the datastore documents, Redis uses, Postgres, MySQL ); staying on the default bridge and being confused why DNS by name fails, create and use a user defined network; publishing every port "just to be safe," accidentally exposing a database to the whole host network; permission denied writes from a non root container onto a root owned volume (fix via image init chown or an entrypoint chown+exec); UID mismatches between host and container on bind mounted dev directories (match UIDs explicitly, or run with in dev); connecting to a sibling container before its process, not just its container, is actually ready (DNS resolves the instant the container exists; readiness is a separate concern that healthchecks address in Level 8); and treating as anything less than permanent, back up first with a throwaway container that tars the volume's contents to a host file.

Prove it: Run two containers on a user defined network so one resolves the other by name, attach a named volume to persist one service's data across a container recreate, and prove the data survived by destroying and re running the container.

Level 8, Advanced Multi Container Apps with Compose.

Capability: Declare a complete multi service stack in a Compose file; know precisely what depends on does and doesn't guarantee (start order, not readiness) and why healthchecks matter; use /variable substitution to keep secrets out of the file itself; run the stack up and down with single commands.

Cluster: declaring a stack (services, image/build, ports, volumes, networks, environment, depends on); what depends on does/doesn't guarantee and why healthchecks matter; /down, Compose's default network, service name DNS; environment files and variable substitution; Compose as reproducible local dev.

Teaching.

Assembling a kitchen by reading a manual aloud one step at a time is what chaining commands feels like for a real multi service app, tedious and error prone. Compose is the kitchen blueprint: one YAML document describing services, how they connect, where storage lives, and startup order, handed to anyone, run with one command, assembled identically every time.

A Compose file is a schema, not a script. It describes desired state, these services, this network, this volume, and computes the delta from whatever already exists and applies only that. Running up twice is safe; it won't double create anything. The top level kinds are services (each maps to one or more containers, image or build context, env vars, ports, volumes, dependencies), volumes (named storage independent of any container), and networks.

The default network and service name DNS are Compose's biggest ergonomic win over raw: every project automatically gets one user defined bridge network, and every service in the file joins it unless configured otherwise. A service named db is reachable at the hostname db from any sibling service, no IPs, no manual, no discovery service. This is the exact user defined bridge DNS mechanism from Level 7, just automated.

depends on controls start order, not readiness, this is the single most commonly misunderstood part of Compose. guarantees the db process has been launched before app starts. It guarantees nothing about whether the database has finished initializing its data directory, is accepting connections, or has loaded a schema. Many datastores take several seconds after process start before they're actually usable, an app connecting the instant it boots will fail. The correct fix is a healthcheck: a command Docker runs repeatedly inside a container to determine real readiness, combined with, which makes Compose wait for genuine health, not just process existence. Three conditions exist: service started (the default, just wait for start), service healthy (wait for healthcheck pass), and service completed successfully (wait for a zero exit, useful for one shot migration jobs).

Named volumes work identically to Level 7 but declared in the file: a top level entry, mounted with under a service. Data in a named volume survives; it's only destroyed by explicitly passing to down, or a direct.

Secrets management: never hardcode credentials in the Compose file. substitution reads from an automatically loaded file in the same directory (that file goes in; commit a with placeholder values instead). Alternatively, points a service at one or more whole files of pairs, a blunter "load everything" approach versus substitution's per variable control.

Everyday commands: (creates+starts, follows logs), (detached), down (stops+removes containers and the default network, volumes survive), (also destroys named volumes, destructive, deliberate only), ps, build (rebuilds services), pull (refreshes services).

Pitfalls: trusting depends on alone without a healthcheck (classic "connection refused" crash loop on first boot, add the healthcheck and, and also write retry with backoff logic in the app itself, since healthchecks are a startup ordering tool, not an ironclad guarantee against every transient blip); publishing the database port to the host unintentionally, remember expose (Compose network only reachability) vs ports (host published, reachable by anyone who can reach the machine) are different keys with very different security implications, and if you must publish for a local GUI client, bind to specifically; misunderstanding the three levels of teardown (down keeps volumes, destroys them, targets one specifically, be deliberate); leaving hot reload bind mounts  in a Compose file used anywhere beyond local dev, use a compose.override.yml that Compose auto merges, keeping the base file mount free for CI/prod like environments; not pinning image versions ( breaking silently weeks later, pin ); secrets committed directly into the Compose file (always + gitignored ); and project name collisions when two different directories share a name, causing resource clashes, set COMPOSE PROJECT NAME or explicitly.

Prove it: Write a Compose file for an app plus its datastore: define both services, wire them on the implicit network with healthcheck gated startup, persist the datastore on a named volume, and bring the whole stack up and down with single commands.

Level 9, Expert Lifecycle, Signals, and PID 1.

Capability: Understand the full container lifecycle and what each transition does at the OS level; know why a naive PID 1 process won't forward signals or reap zombies; ensure exec form CMD/ENTRYPOINT, a working SIGTERM handler, and (where needed) a proper init process; use restart policies and healthchecks as first class lifecycle inputs.

Cluster: the container lifecycle (created, running, paused, stopped, removed); PID 1 responsibilities and why a normal process as PID 1 doesn't reap zombies or forward signals by default; how sends SIGTERM then SIGKILL after a grace period; writing apps that handle SIGTERM for graceful shutdown; exec vs. shell form's effect on signal delivery; init processes/tini for signal forwarding and reaping; restart policies and healthchecks as lifecycle inputs.

Teaching.

A diner closing for the day flips the sign to "Closed" and locks the door, a reasonable staff finishes the plate already on the grill, hands it off, then leaves. Staff wearing noise cancelling headphones who never saw the sign get the power cut after thirty seconds, every plate hits the floor. That's the entire difference between graceful and non graceful container shutdown, and whether it happens depends entirely on two things: whether your app is (or is properly forwarded signals as) PID 1, and what form your CMD/ENTRYPOINT uses.

Container lifecycle states: created (layers assembled, writable layer added, network/mounts attached, no process running yet); running (the entrypoint process is alive, the only state doing actual work); paused (the kernel cgroup freezer suspends processes in memory without killing them, rare in practice, via ); stopped/exited (entrypoint terminated; writable layer and metadata still exist, you can inspect logs, copy files out, even restart); removed ( deletes the writable layer and metadata, irreversible). The transition you care about most is running becomes stopped, which is what triggers.

What actually does: sends SIGTERM to the process at PID 1 inside the container; waits up to a configurable grace period (default 10 seconds); if the process hasn't exited, sends SIGKILL, which the kernel delivers unconditionally, it cannot be caught, blocked, or ignored. SIGKILL is the floor drop: everything in memory (in flight requests, open transactions, partial writes) simply vanishes. Your job is to finish and before SIGKILL lands.

Why PID 1 is special: inside a Linux process namespace, PID 1 gets unique kernel treatment. First, signal defaults are suppressed, the kernel does not deliver a signal's default action to PID 1 unless the process explicitly installed a handler for it. If your app doesn't trap SIGTERM and happens to be PID 1, the signal is silently dropped, the app keeps running, Docker's grace period expires, SIGKILL lands. Second, zombie reaping: when any process in the namespace exits, it becomes a zombie until its parent calls wait. Normally init (PID 1) reaps orphaned zombies; if your app is PID 1 and never calls wait, zombies accumulate and can eventually exhaust the process table. Most application runtimes (Node, Python web servers, JVMs) were never written to handle either PID 1 responsibility, which is fine, as long as you compensate.

Exec form vs. shell form is the concrete mechanism behind most silent graceful shutdown failures. Shell form  becomes, the shell is PID 1, your app is a mere child. SIGTERM arrives at the shell; most shells don't forward it to children; your app never sees it; the grace period expires; SIGKILL kills the shell and everything under it, abruptly. Exec form  calls execve directly, no shell wrapper, your process is PID 1, receives SIGTERM directly, and (if you've registered a handler) can drain and exit cleanly. Rule to internalize: exec form is the only correct choice for a production CMD/ENTRYPOINT. If you need a startup wrapper script (setting env vars, running migrations before the server starts), the very last line must exec into your real app, exec replaces the shell process in place rather than spawning a child, so your app inherits PID 1. Skipping exec at the end silently reintroduces the same shell trap.

Writing the SIGTERM handler is the application side half. It must: stop accepting new work, finish in flight work, release resources (DB connections, file locks), and exit with an appropriate code, plus a safety net timeout that force exits slightly before Docker's SIGKILL would land, as a circuit breaker against any bug in the drain logic itself. In Node this is (stops accepting new connections, fires the callback only once existing ones finish) inside a handler. In Go, is purpose built for exactly this. In Python, the signal module registers a handler that closes the server and calls.

The init process alternative: tini. If patching application code isn't practical (third party binaries, complex runtime signal semantics), run the app under a minimal init that registers signal handlers, forwards all signals to the child process group, reaps zombies, and exits with the child's exit code so container exit codes stay meaningful. Docker ships tini built in, activate with or in Compose, with no installation needed. You can also install it directly in the image ( followed by ), useful in environments (like Kubernetes) where you can't easily set.

Restart policies govern what happens when the entrypoint process exits: no (default, never restart), (restart only on non zero exit, optionally capped retries), always (restart unconditionally, even on clean exit, survives daemon restarts), (like always but respects an explicit manual stop). A restart policy is not a substitute for graceful shutdown, a crash loop that drops data every SIGKILL cycle isn't resilience, it's repeated data loss with extra steps.

Healthchecks as lifecycle inputs: defines a probe Docker runs periodically, producing a status (starting/healthy/unhealthy) that orchestrators use to route traffic and trigger restarts. is a grace window after container start during which failures don't count toward the retry limit, useful for slow starting JVM apps. If a healthcheck goes unhealthy during a graceful shutdown drain (because you've already stopped accepting new connections), that's expected, the container should exit cleanly moments later.

The stop grace period is configurable at three levels of specificity, a Dockerfile's STOPSIGNAL (changes which signal is sent first, e.g. nginx prefers SIGQUIT), or Compose's stop grace period. Set it longer than your worst case in flight work, the default 10 seconds is almost always too short for anything beyond the simplest stateless service; a batch worker processing 2 minute jobs legitimately needs a multi minute grace period.

Pitfalls: shell form CMD (signals die at the shell); a wrapper script that forgets the trailing exec (same shell trap, just relocated); a grace period shorter than actual work duration (every graceful stop degrades into a SIGKILL, dropping work); a SIGTERM handler that calls immediately without actually draining connections (in flight requests see connection resets); zombie accumulation from a PID 1 that never waits on its spawned children (fix with tini); an async drain handler with a bug that never resolves, the safety net timeout is what saves you here; on a batch worker that completes and exits cleanly with code 0 (it'll restart pointlessly, use for workers); and trusting depends on for teardown order, not just startup, Compose sends SIGTERM to all services roughly simultaneously on down, so a service's drain logic must tolerate an already gone downstream dependency.

Prove it: Make a container shut down gracefully: ensure the app is PID 1 (or run under an init), handle SIGTERM to drain and exit cleanly within the stop grace period, and demonstrate that an in flight unit of work completes instead of being killed mid flight.

Level 10, Master Registries and the Path to Orchestration.

Capability: Understand registry push/pull mechanics and mutable tag vs. immutable digest semantics; build multi architecture images; navigate private registry auth and image signing/provenance at a conceptual level; articulate precisely where single host Docker ends and orchestration begins.

Cluster: how registries work (push/pull, repositories, tags, immutable digests, content addressing); tagging strategy for traceable deploys; multi architecture images and manifest lists; private registries and pull authentication; image provenance/signing concepts; the conceptual leap to orchestration (desired state, scheduling, replicas, rolling updates, service discovery, self healing); where Compose ends and Kubernetes style orchestration begins.

Teaching.

A registry works like a music label's master vault: a musician's studio recording (your ) is uploaded to a central vault (the registry), and every downstream consumer pulls from there. The vault stores content addressed blobs by exact SHA 256 hash, it never silently swaps out "latest pop hit" underneath you. A tag is a post it note stuck to a particular digest; post its can be moved. A digest is the hash itself and cannot be reassigned.

Mechanically, a registry is content addressable blob storage behind a REST API. uploads two kinds of objects: layer blobs (each compressed filesystem layer, identified by the SHA 256 of its compressed content, shared and deduplicated across images that happen to share layers, which is why pulling a second image sharing a base with something you already have is fast) and the image manifest (a JSON document listing layer digests in order plus the image config, hashing this manifest produces the image digest you see as; change one byte anywhere, even a label, and the digest changes). A tag is an entry in the registry's tag index mapping a human name to a manifest digest, mutable, reassignable by anyone with push access. For multi architecture support, an image index (manifest list) references one manifest per platform; a single tag resolves through the index to the correct architecture specific manifest automatically.

Tagging strategy: semantic versions (v2.1.0) are conventionally immutable once pushed, safe to hardcode; rolling channels (stable, edge) are explicitly moving pointers; latest is the universally misused default that means only "whatever was pushed last without a tag," nothing about recency, treat it as development only; build metadata tags (, embedding a Git SHA or timestamp) give CI traceability. The practical production rule: tag with a version or commit SHA for human traceability, and additionally record the digest at push time as the authoritative deployment reference, bypasses the tag index entirely and either gets you exactly those bytes or fails outright; it can never silently hand you something else.

Multi architecture images: built via with a dedicated driver builder, then produces per platform manifests merged into one index. The default builder does not support this and will silently no op or error, you need the dedicated builder context.

Private registries and auth: managed cloud options (ECR, Google Artifact Registry, ACR) delegate auth to the cloud IAM system, typically exchanging a short lived token for credentials; self hosted registry/Distribution suits air gapped environments; GHCR integrates with GitHub repo access controls. Credentials live in or, preferably, a credential helper backed by the system keychain rather than plaintext.

Signing and provenance answer "was this image actually produced by my pipeline, untampered?" Cosign/Sigstore signs image digests (via a key or keyless OIDC backed identity), storing the signature alongside the image in the registry, verifiable by admission controllers before a pod is allowed to start. SLSA provenance attestations attach supply chain metadata (who built it, from what commit, on which system). Both ecosystems are actively maturing, verify current docs before adopting. Conceptually: the digest proves what the bytes are; a signature proves who produced them.

The conceptual leap to orchestration, the hospital analogy: a single nurse on a shift handles a patient ( on one host); a hospital guarantees coverage regardless of individual call outs, routes overflow, and doesn't care which nurse fulfills the role, only that the desired staffing state holds. That's the shift from imperative single host Docker to a declarative, desired state orchestrator. Concretely: you don't say "start three copies on hosts A, B, C", you say "there should always be three replicas," and the scheduler figures out placement, reacting to failures, restarting on healthy nodes. A Service abstraction gives you a stable virtual IP/DNS name that load balances across however many replicas are currently healthy, the same service name DNS idea from Compose (Level 8), just spanning physical machines instead of one host's bridge network. Rolling updates start new replicas, wait for health (the exact healthcheck concept from Level 8/9, now called a liveness/readiness probe), then retire old ones, zero downtime deploys fall out of the model rather than requiring heroics. Self healing: if a node disappears, its workloads reschedule elsewhere automatically; a container that's running but unresponsive gets killed and replaced based on its liveness probe.

Every concept mastered across this whole ladder maps directly onto an orchestrator level counterpart: images stay universal (same registry, stricter digest/signature enforcement); a container becomes a Pod (Kubernetes), the actual scheduling unit, possibly multiple tightly coupled containers sharing a network namespace; PID 1/signal handling (Level 9) is unchanged in mechanism, just triggered by rolling updates and node drains instead of manual, with terminationGracePeriodSeconds as the knob; user defined bridge networking becomes a ClusterIP Service backed by iptables/eBPF; published ports become NodePort/LoadBalancer Services provisioning external IPs from the cloud automatically; named volumes become PersistentVolumeClaims, fulfillable by cloud disks or NFS and re attachable to a replacement pod on a different node, something a local Docker volume fundamentally cannot do; bind mounts are replaced by ConfigMap/Secret volume mounts, since a pod could land on any node; a single Docker HEALTHCHECK splits into three distinct, independently thresholded probes, liveness (restart if unhealthy), readiness (pull out of the load balancer until ready), and startup (delay liveness checking for slow starters); a Compose service becomes a Deployment (stateless) or StatefulSet (ordered, stable identity); depends on+healthcheck becomes init containers (run to completion before the main container starts) plus readiness probes, Level 8's central lesson, "depends on never means ready," matters more here, not less; and itself becomes Kubernetes manifests or Helm charts, applied declaratively via, same philosophy, larger vocabulary and scope.

Where Compose ends and Kubernetes begins: Compose is excellent for local development, single host deploys you personally own, and CI integration test scaffolding, it is not designed for multi host scheduling, automatic rescheduling after node failure, fine grained RBAC, metric driven autoscaling, or platform level canary/blue green delivery. Kubernetes (and lighter alternatives like Docker Swarm or Nomad) picks up exactly there. Every concept in this ladder is a genuine prerequisite, Kubernetes assumes you already know what an image, a layer, a network, a volume, a healthcheck, and a graceful shutdown signal actually are; it does not hide poor container behavior, it amplifies it across a fleet.

Pitfalls: relying on latest in production (mutable, two fleet nodes can silently run different images depending on cache timing; always tag with version/SHA and record the digest); pushing without recording the digest (recoverable via, but an easy step to forget under pressure, let CI capture it automatically); attempting multi arch builds with the default builder (silently produces nothing or errors, create a dedicated driver builder first); baking credentials into an image (same permanent layer problem from Levels 4 and 6, the registry level mitigation is a private registry plus registry side scanning as a safety net, not a substitute for never doing it); ignoring scan results after push, vulnerabilities are discovered continuously, so integrate scanning as a blocking CI step and re scan periodically even without code changes; treating a Compose file as a direct Kubernetes migration path, tools like Kompose give you a starting point, not a finished production config, since volume/network/probe semantics all need rethinking for the cluster context; forgetting that orchestrators amplify sloppy signal handling, a missed SIGTERM is mildly annoying on one host but means routine dropped requests on every rolling deploy across dozens of replicas; and conflating "Kubernetes has a large API surface" with "orchestration is inherently complicated", the core desired state/scheduler/service discovery/rolling update model is universal, and managed offerings (EKS, GKE, AKS) absorb most control plane operational burden; choose the tool matching your organization's actual scale.

Prove it: Push a properly tagged image to a registry, reference it by immutable digest, and write a one page architecture note mapping each single host concept you've mastered (image, lifecycle, network, volume, healthcheck) to its orchestrator level counterpart, and where the abstraction changes.

Glossary.

ADD, COPY plus auto URL fetch and auto archive extraction. Prefer COPY; reserve ADD for when you specifically need the extraction behavior.

Alpine, Minimal ( 5MB) Linux distro on musl libc + busybox. Small and fast to pull; occasional glibc compatibility surprises with native binaries.

Attach, connects your terminal to a running container's PID 1; unlike exec, Ctrl+C here can signal (and stop) the main process.

Base image, The image named in a Dockerfile's first FROM. is the special empty base.

Bind mount, A host filesystem path mounted directly into a container; changes are visible on both sides immediately. Couples the container to the host's directory layout.

Bridge network, Docker's default virtual network driver. The default bridge gives IP connectivity with no DNS; user defined bridges add DNS based service discovery.

Build argument (ARG), A build time only variable via; does not persist into the running container but does appear in build history, so never carries secrets.

Build cache, Docker's mechanism for reusing previously built layers when instructions and their inputs are unchanged.

Build context, The full directory tree sent to the daemon before any Dockerfile instruction runs.

Build target, A named intermediate multi stage build stop point, via.

CMD, Default command (or arguments, alongside ENTRYPOINT) for a container; only the last CMD in a file counts; fully replaceable at time.

Container, A running or stopped instance of an image; an isolated process using namespaces + cgroups, not a VM.

Container lifecycle, created becomes running becomes paused becomes stopped (exited) becomes removed.

Container registry, see Registry.

COPY / COPY from, Copies files from the build context (or a prior stage/external image via ) into the image.

Daemon, dockerd, the background service managing images/containers/networks/volumes.

Desired state, The orchestration concept of declaring target configuration and letting a control loop reconcile reality toward it.

Digest, Immutable SHA 256 hash of an image manifest; pin to it for guaranteed reproducibility.

Distroless, Base images with only the language runtime, no shell/package manager, minimal attack surface, harder interactive debugging.

docker compose / Docker Compose, Tool + YAML format for defining and running multi container apps on a single host.

Dockerfile, The plain text, layer by layer build recipe.

ENTRYPOINT, The fixed executable a container always runs; not overridable by args (only by ).

ENV, Bakes an environment variable into the image and its running containers; visible via, never for secrets.

Exec form, JSON array instruction syntax; no shell wrapper, signals reach the process directly.

EXPOSE, Documentation only; does not publish a port.

FROM, The first instruction, declaring the base image; multiple FROMs create multi stage builds.

Graceful shutdown, Catching SIGTERM, finishing in flight work, exiting cleanly before SIGKILL.

Healthcheck, A periodic probe command determining container health; gates Compose's service healthy dependency condition and orchestrator liveness/readiness.

Host network; container shares the host's network namespace directly, no NAT, no isolation.

Image, Read only layered filesystem snapshot + metadata; the template containers are created from.

Image scanning / Vulnerability scan, Cross referencing an image's packages against CVE databases (Trivy, Grype, Snyk, Docker Scout).

Image signing, Cryptographic signing of a manifest for provenance verification (Docker Content Trust/Notary; Sigstore/Cosign).

Init process, A minimal PID 1 that forwards signals and reaps zombies (tini is the canonical example).

Kubernetes, The dominant open source container orchestration platform; desired state reconciliation across a cluster.

Layer, A single read only filesystem diff from one Dockerfile instruction; content addressed, shared across images with a common ancestry.

Manifest list / Multi architecture image, A tag mapping to multiple platform specific manifests, so one reference works across CPU architectures.

Multi stage build, A Dockerfile with multiple FROMs separating build time tooling from the shipped runtime.

Named volume, Docker managed persistent storage referenced by name, independent of any container's lifecycle.

Non root user, A container process running as a UID other than 0, limiting damage from an escape.

Orchestration / OCI, Automated fleet scale container lifecycle management; OCI is the standards body defining the Image and Runtime specs for interoperability.

PID 1, The first process in a namespace; receives unhandled by default signals and is responsible for zombie reaping.

Port publishing, mapping a host port to a container port; distinct from (and required alongside) EXPOSE.

Pull / Push, Downloading from / uploading to a registry.

Registry / Repository, A server storing and distributing images (Docker Hub, GHCR, ECR, self hosted); a repository is a named collection of tagged images within it.

Restart policy, no / always / /, governing automatic restart on exit.

Rolling update, Incrementally replacing replicas to maintain availability during an update.

RUN, Executes a build time command, committing the result as a layer.

Secret leakage, Sensitive data persisting in an image layer even after a later layer "deletes" it; mitigated with BuildKit mounts.

Service (Compose/Swarm), A named application component definition; at runtime, one or more containers fulfilling it.

Service discovery, Resolving sibling containers by name via Docker's embedded DNS on a user defined network.

Shell form, String instruction syntax run via; convenient for RUN, dangerous for CMD/ENTRYPOINT due to signal handling.

SIGKILL, Uncatchable signal 9; immediate, unconditional termination.

SIGTERM, Signal 15; the default polite "please exit" signal Docker sends first, with a grace period before SIGKILL.

Slim image, An official image variant stripping docs/caches while keeping glibc and a shell; a middle ground between full and distroless.

Tag, A mutable, human readable pointer to a specific image manifest.

Tini, The canonical minimal init process for correct signal forwarding and zombie reaping in containers.

tmpfs, A RAM backed mount; never touches disk, gone when the container stops.

Union filesystem, The layered storage driver (OverlayFS) merging read only layers plus one writable layer into a single coherent view via copy on write.

USER, Sets the user for subsequent instructions and the runtime process; best practice pairs it with a dedicated non root account.

User defined network, An explicitly created Docker network providing embedded DNS based service discovery by name.

Volume, Docker's general persistent storage abstraction, encompassing named volumes and (loosely) bind mounts.

Writable layer, The thin, ephemeral read write layer added atop an image's read only layers when a container is created; discarded on.

Zombie reaping, Cleanup of exited but uncollected child processes; PID 1's job, handled automatically by a proper init like tini.

Verify all version specific limits, defaults, and exact CLI flags against current official Docker documentation, behaviors evolve between releases.


Part 5. Images Vs Containers.

Images vs Containers: The Mental Model.
The single load bearing distinction: an image is a frozen, read only template; a container is a live process running on top of a thin, ephemeral writable layer.

Tier: Beginner Lesson handle: Pull a public image, run it interactively and detached, list running vs. stopped containers, then stop and remove the container while keeping the image, and explain in one paragraph why the image survived but the container's filesystem changes did not.

Intuition.

Before you touch a single command, get this picture into your head, because every other Docker concept builds on it.

Imagine a recipe for chocolate chip cookies. The recipe itself is not a cookie. It is a set of instructions, fixed on paper, that you can follow as many times as you want. Every time you follow it you get a fresh batch, you don't consume the recipe, you just use it. The recipe can sit on your shelf indefinitely. You could hand a photocopy to a friend, who would bake their own identical batch.

Now imagine actually baking a batch. The moment you start, you have a live process: a bowl of dough, an oven at temperature, a timer counting down. While it bakes you can add extra chocolate chips to this batch. You can decide to pull it out early. When the batch is done, the cookies exist. They are real and tangible and will eventually be eaten or go stale. If you want another batch, you go back to the recipe, not to the old cookies.

That recipe is the image. The live baking session, the running process with its own bowl and its own modifications, is the container.

An image is a read only, layered filesystem snapshot plus some metadata about how to start a process. It lives on your disk, or in a registry like Docker Hub, until you delete it. You never "run out" of an image by using it. You can create a hundred containers from the same image simultaneously and each one gets its own private workspace.

A container is a process (or a small tree of processes) running in an isolated environment. When Docker starts a container from an image, it adds a thin writable layer on top of the image's read only layers. Everything the container writes, log files, cache files, anything, goes into that writable layer and only that writable layer. The underlying image layers are never touched. When the container stops and you remove it, that writable layer is thrown away. The image is untouched and ready to spawn the next container.

This is the foundational insight: container state is ephemeral by design. Unless you deliberately wire in a persistent volume (covered in a later rung), anything your container writes will not survive its own removal. This is not a bug, it is the feature that makes containers predictable, reproducible, and safe to deploy in bulk.

What's Actually Happening.

The union filesystem.

Docker images are built as a stack of read only layers. Each instruction in a Dockerfile produces one layer. When you pull an image, you are pulling those layers to your local disk. The layers are content addressed: each is identified by a cryptographic hash of its contents. If two images share a base layer, Docker stores that layer only once. This is why pulling a second image from the same base is dramatically faster than the first pull, most of the work is already done.

When a container starts, the Docker engine (specifically the storage driver, typically OverlayFS on Linux) mounts all the image's read only layers together as a unified view and places a fresh, empty read write layer on top. From inside the container, the filesystem looks like one coherent tree. The container process has no idea it is looking at a stack of layers. It just sees files.

If the container reads a file that lives in a lower read only layer, it reads it directly from there. If it writes to that file, the storage driver copies the file up into the writable layer first (a "copy on write" operation), then modifies the copy. The original in the read only layer is never changed. Other containers running from the same image still see the original.

When the container is removed, the writable layer is deleted. The read only layers that form the image remain on disk exactly as they were.

What "running" actually means.

A container is not a virtual machine. It is not emulating hardware. It is an ordinary Linux process (or group of processes) that the kernel isolates using two long standing Linux kernel primitives:
Namespaces, each container gets its own view of the process table, network interfaces, hostname, mount points, and user IDs. The container thinks it is alone on a machine. It cannot see the host's other processes, and by default it cannot reach other containers.
cgroups (control groups), the kernel uses cgroups to enforce resource limits. You can cap a container's CPU shares, memory ceiling, and I/O bandwidth. Without cgroups, a runaway container could starve the host.

Because there is no hypervisor and no hardware emulation, a container starts in milliseconds. The process that runs inside the container is literally listed in your host's process table, you can see it with on the host. The isolation is real, but it is logical, not physical.

The registry pull run loop.

Images can live in three places:
A registry, Docker Hub is the default public registry. Private registries (AWS ECR, GitHub Container Registry, self hosted) work the same way. An image in a registry is identified by a name and a tag, like, or more precisely by a digest, like.
Your local image cache, when you pull or build an image it lands here. shows everything in the local cache.
A running or stopped container, the container has its own writable layer layered on top of the cached image layers.

The loop is:

compresses the pull and run steps: if the image is not in your local cache, Docker pulls it automatically before starting the container.

Tags, digests, and what "latest" actually is.

A tag is a human readable label pointing to a specific image manifest. is a tag. Tags are mutable, the owner of an image can push a new version of the image under the same tag at any time. If you pull today and again next week, you might get different bytes.

A digest  is immutable. It is the hash of the image manifest. If you pin to a digest, you are guaranteed to get exactly the same image bytes every time, regardless of what the tag owner does later.

For learning and exploration, tags are fine. For production deployments, pinning to a digest is a best practice (covered in depth on rung 10).

Image names and what the parts mean.

The full name of an image has up to four parts:

Examples:
nginx, short for, the variant from the official nginx image, a user or organization image on Docker Hub, same app on GitHub Container Registry

When the registry is omitted, Docker Hub is assumed. When the tag is omitted, latest is assumed. latest is just a convention, it is not magic.

The Workflow (copy this).

Work through these steps in order. Type every command yourself; do not copy paste blindly. The goal is to build muscle memory for the loop.

Step 1, pull an image without running it.

Docker fetches the image from Docker Hub and stores it in your local cache. You will see individual layer pull progress. Notice that layers are downloaded in parallel.

Step 2, inspect your local image cache.

You will see a table with columns: REPOSITORY, TAG, IMAGE ID, CREATED, SIZE. The IMAGE ID is a shortened form of the image's content hash. Note the size, for nginx it is typically in the tens to low hundreds of megabytes depending on the variant.

The image is on your machine. No container exists yet.

Step 3, run an interactive container.

Flag breakdown, keep stdin open (interactive), allocate a pseudo TTY (gives you a proper shell prompt), give the container a human readable name instead of the random one Docker generates
nginx, the image to use
bash, override the default startup command with a bash shell

You are now inside the container. Your prompt changes to something like. You are root inside the container (this is a beginner default; running as root is something to fix on rung 6).

Try creating a file:

The file exists inside this container's writable layer. Now exit:

You are back on your host. The container stopped when the shell exited.

Step 4, list all containers, including stopped ones.

The flag means "all", without it, shows only running containers.

The container is stopped (Exited), not deleted. It still occupies disk space because its writable layer still exists. If you started it again with, would still be there, the layer persists as long as the container object exists.

Step 5, run a detached container.

Flag breakdown, detached mode; the container runs in the background, publish the container's port 80 to your host's port 8080
nginx, this time we don't override the command, so nginx starts normally

Docker prints the container ID and returns your prompt immediately. The container is running in the background.

Verify it is running:

Open in a browser. You should see the nginx welcome page. That page is being served by a process inside the container.

Step 6, inspect the running container's logs.

This shows stdout and stderr from the container process. Every request you made to appears in the nginx access log here.

You can follow logs in real time with:

Press Ctrl C to stop following (this does not stop the container).

Step 7, stop the running container.

Docker sends SIGTERM to the main process inside the container. If the process does not exit within a grace period (default: 10 seconds), Docker sends SIGKILL. The container transitions to the Exited state. Confirm:

Both mybox and webserver now appear as Exited.

Step 8, remove the containers.

You can name multiple containers on one line. This permanently deletes both containers and their writable layers. Confirm they are gone:

Empty output (or only containers from other sessions).

Step 9, confirm the image is still there.

The image survived. You removed the containers, the live instances with their writable layers, but the image itself, the frozen template, was never touched. You can spin up a hundred new containers from it right now.

Step 10, remove the image (optional cleanup).

This deletes the image from your local cache. If you run a container from it again, Docker will re pull it from the registry. Note: will refuse to delete an image if a container (even a stopped one) still references it. You must remove the containers first.

Produce the Artifact.

Write one paragraph, by hand, in your own words, without looking at the lesson, that explains the following scenario to a skeptical colleague:
"I ran a container, edited a config file inside it, stopped the container, removed it, and then ran a new container from the same image. The config change was gone. Why?"

Your answer should mention: the image's read only layers, the container's writable layer, what happens to that layer on, and why the image itself was unaffected.

Here is a skeleton to fill in. Do not copy it verbatim, it is scaffolding, not a script.

Your explanation (fill this in):

When you edited the config file inside the container, the change went into. This layer sits on top of the image's layers, which are never modified. The image itself is a, so running a second container from the same image gives you a writable layer, completely separate from the first one. When you ran, Docker. The image was untouched because.

Once you can write that paragraph fluidly, you have internalized this rung's core concept.

Pitfalls.

Pitfall 1: Confusing (running only) with (all).

Symptom: You run a container, it exits, you type, and it seems to have vanished. You run it again. Now you have two stopped containers silently accumulating on disk.

Fix: Almost always use when you are debugging or cleaning up. Use plain only when you specifically want "what is running right now."

Pitfall 2: Thinking deletes the container.

Symptom: You stop a container and assume it is gone. Days later, shows dozens of stopped containers eating disk space.

Fix: puts the container in the Exited state. The container object and its writable layer still exist. To truly clean up you need. For one shot containers you know you will not restart, use, this flag automatically removes the container when it exits.

Pitfall 3: Assuming latest is always up to date.

Symptom: You pull, do some work, come back two months later, pull again, and now the image has different software versions. Your tests fail.

Fix: Understand that latest is a tag like any other, the image owner controls what it points to. For reproducibility, pin to a specific version tag like. For true reproducibility, pin to a digest. For learning, latest is fine.

Pitfall 4: Trying to an image while a container still references it.

Symptom:

Fix: Remove the container(s) first, then remove the image.

Or use to force, but understand you are telling Docker to untag the image; the layers will not be garbage collected until all containers referencing them are gone.

Pitfall 5: Writing important data inside the container and then removing it.

Symptom: You run a database container, populate it with data, remove the container, and the data is gone forever.

Fix: Never rely on the container's writable layer for data you care about. Use a Docker volume or a bind mount to persist data to a location outside the container's lifecycle. This is covered in depth on rung 7.

Pitfall 6: Running everything as root inside the container.

Symptom: When you run bash inside a container derived from most official images, you land as root. This feels fine for experimentation but is a security problem in production, if a process inside the container escapes the namespace isolation, it has root on the host.

Fix: For this beginner rung, just be aware of it. Rung 6 teaches you how to create a non root user in your Dockerfile and drop privileges before the main process starts.

Pitfall 7: Forgetting the difference between the image ID and the container ID.

Symptom: You copy the ID from and try to use it in. Docker says it cannot find the container.

Fix: shows image IDs. shows container IDs. They are different objects with different IDs. Use names (set with ) to avoid confusion:

Names are mandatory for containers you intend to manage by hand. Auto generated names like romantic turing are cute but hard to type.

Pitfall 8: Port conflicts when running multiple containers.

Symptom: You try to run a second container with and get:

Fix: A host port can only be bound by one process at a time. Either stop the first container, or map the second container to a different host port:

The container's internal port (80) does not matter, you can have many containers all listening on port 80 internally; what matters is that each maps to a different host port.

Terms Used.

Image
A read only, layered filesystem snapshot plus metadata (environment variables, default command, exposed ports, etc.). An image is a template. It does not run; it is used to create containers. Stored in your local image cache and in registries.

Container
A running (or stopped) instance created from an image. Each container has its own writable layer on top of the image's read only layers. The container's writable layer is ephemeral, it is discarded when the container is removed.

Layer
A discrete unit of filesystem change within an image. Images are composed of a stack of layers. Layers are content addressed (identified by hash) and shared across images that descend from the same base.

Writable layer (container layer)
The thin read write layer added on top of an image's read only layers when a container starts. All writes the container makes go here. Discarded on.

Copy on write (CoW)
The mechanism by which a container appears to modify a file that lives in a read only image layer: the storage driver copies the file into the writable layer before modifying it. The original in the image layer is never changed.

Registry
A server that stores and distributes images. Docker Hub is the default public registry. Organizations often run private registries (AWS ECR, GitHub Container Registry, etc.).

Tag
A human readable label pointing to a specific image manifest within a repository. Tags are mutable, they can be moved to point to a newer image. Example.

Digest
An immutable content addressed identifier for an image manifest, in the form. Pinning to a digest guarantees byte for byte reproducibility.

Namespace (Linux)
A kernel mechanism that gives a process its own isolated view of system resources: process IDs, network interfaces, hostname, filesystem mount points, user IDs. Docker uses namespaces to isolate containers from each other and from the host.

cgroup (control group)
A Linux kernel mechanism for limiting and accounting for resource usage (CPU, memory, I/O) of a group of processes. Docker uses cgroups to enforce resource limits on containers.

Downloads an image from a registry to your local image cache. Fetches only layers not already present locally.

Lists images in the local image cache.

Creates and starts a container from an image. If the image is not cached locally, pulls it first. Accepts a large number of flags for ports, volumes, names, resource limits, and more.

Lists running containers. With the flag, lists all containers including stopped ones.

Sends SIGTERM to the main process of a running container, then SIGKILL after a grace period. Transitions the container to Exited state. Does not delete the container.

Deletes a stopped container and its writable layer. Irreversible.

Deletes an image from the local cache. Will refuse if any container (even stopped) still references the image.

Streams the stdout/stderr output of a container's main process.

Detached mode
Running a container in the background. Docker returns the container ID and your shell prompt immediately.

Interactive mode
Running a container with an attached terminal  and open stdin, allowing you to interact with a shell inside the container.

Port publishing
Forwards a port on the host to a port inside the container. Without this, the container's ports are reachable only from within Docker's internal network.

A flag that automatically removes the container when it exits. Useful for one shot containers.

Going Deeper.

What to study next.

On this rung's mechanics:
Read the Docker documentation page on storage drivers and OverlayFS. Understanding why copy on write is fast (reading from lower layers is nearly zero cost; only the first write to a file triggers a copy) will demystify a lot of Docker performance behavior.
Look up and. The JSON output is verbose, but scanning it once makes the mental model concrete: you can literally see the layer IDs stacked up, the writable layer path on disk, the environment variables baked into the image, the command that will run, and the networking configuration.
Run to see a breakdown of how much disk space images, containers, and volumes are consuming. When your disk fills up with dangling images, is your friend, but read its output before confirming.

Useful variations to try, Alpine Linux is a tiny (under 10 MB) image. Its shell is sh, not bash. Try it for quick throwaway experiments; it pulls in seconds., while webserver is running, exec opens a second shell inside the same container without stopping it. This is how you debug a running container., copies a file out of a stopped container to your host. Useful for rescuing data before.

On the registry side:
Visit hub.docker.com and browse the official images. Read the page for nginx or postgres. Notice the different tags and what the variants (, ) mean. This prepares you for rung 6's discussion of base image choice.

Bridge to rung 2.

You have now used images that someone else built. Rung 2 teaches you how to produce your own image by writing a Dockerfile. You will author the build recipe, the thing that creates the frozen template, rather than just pulling and running someone else's. The loop becomes: write Dockerfile becomes becomes becomes your own application container.

Everything from this rung applies directly: the image you build will be the same kind of read only layered template, your containers will get the same ephemeral writable layer, and / / work identically. The new skill is authoring the recipe, not consuming it.


Part 6. First Dockerfile.

Your First Dockerfile.
From consumer to producer: Author a Dockerfile, build your own image, and run it, seeing the build sequence firsthand.

Tier: Beginner Lesson handle: Write a Dockerfile that packages a small app, build it with a meaningful tag, run it, reach it from the host, change one source line, rebuild, and observe which steps re run.

Intuition.

In L01 you consumed images, you pulled something off Docker Hub and ran it. That felt like buying a pre made meal. Writing a Dockerfile is learning to cook: you specify ingredients, preparation steps, and the final shape of the dish, and Docker produces a repeatable, portable image from those instructions.

Think of a Dockerfile as a recipe card. Each instruction on the card ("add flour", "bake at 180°C for 30 minutes") corresponds to one line in your file. Docker follows the card top to bottom, exactly once, and at the end you have a finished image, the cooked dish, that you can serve (run as a container) as many times as you want without re executing the recipe.

The critical insight to hold onto: the Dockerfile is read at build time; the container lives at run time. When you write, that command executes during the build. The resulting node modules directory is baked into the image. By the time someone runs the container, is ancient history, it already happened. This distinction between build time and run time shows up constantly in Docker and is worth internalizing early.

What's Actually Happening.

The build process, step by step.

When you run, Docker:
Collects the build context, a snapshot of files it can read from (more on this in L04; for now, think "the directory you point it at").
Reads your Dockerfile top to bottom.
Executes each instruction as a separate step.
After each step, commits the filesystem state as a new read only layer.
At the end, stacks all those layers into the final image and tags it with the name you provided.

Each layer is identified by a hash of its contents. If Docker has already seen a given layer (because the instruction and its inputs haven't changed), it reuses the cached result rather than re running that step. This is the build cache, and it's why the second build is almost always faster than the first. You'll exploit this deliberately in L03; for now, just notice it happening.

Core instructions and what they do.

Every Dockerfile starts here. This declares the base image, the starting filesystem your subsequent steps will modify. means "begin with a minimal Debian image that already has Python 3.12 installed." Without FROM, you have nowhere to start. Docker reads this first and pulls the base image if it isn't already local.

Sets the current working directory inside the image for all subsequent RUN, COPY, ADD, CMD, and ENTRYPOINT instructions. If the path doesn't exist, Docker creates it. Think of it as cd + combined. Prefer this over sprinkling cd inside RUN commands, it's explicit and the intent is clear.

Copies files from the build context (your local machine) into the image filesystem. copies app.py from the build context root into WORKDIR. This is a build time transfer, changes you make to app.py after the build are invisible to the container until you rebuild.

Executes a shell command during the build. The result (new files, installed packages, compiled binaries) is captured in a new layer. Common uses. Each RUN is one layer; you'll learn to chain commands with in L03 for this reason.

Sets an environment variable that is available both during subsequent build steps and at container runtime. Good for things like or. Avoid using ENV for secrets, they end up baked into the image and are visible to anyone who inspects it.

Documents which port the container's process will listen on. This is metadata only, it doesn't actually open or publish the port. Think of it as a comment that tools and operators can read. The actual port publishing happens at time with.

Specifies the default command to run when a container starts from this image. Only the last CMD in a Dockerfile takes effect. This is the run time entry point, Docker doesn't execute it during the build at all. The array form (called exec form) is preferred because it avoids wrapping the command in a shell, giving you cleaner signal handling (crucial in L09).

Tags and the implicit latest.

When you build with, you are assigning the name myapp and the tag to the resulting image. Tags are just mutable labels, aliases for an image ID.

If you omit the tag, Docker automatically applies the tag latest. This is a convention, not a guarantee of recency. An image tagged latest is simply whatever was most recently built and tagged that way. Many teams avoid relying on latest in production for exactly this reason, but for local exploration it's fine.

You can apply multiple tags to the same image after the fact with.

The Workflow (copy this).

This is the loop you will repeat hundreds of times as a Docker practitioner. Follow it in order right now.

Step 1, Create a project directory

Step 2, Write the app

Create app.py:

This is the smallest possible HTTP server in Python's standard library, no dependencies beyond Python itself.

Step 3, Write the Dockerfile

Create Dockerfile (no extension) in the same directory:

Step 4, Build the image

Read the output carefully. You will see something like:

Each bracketed line is one build step. The numbers after the step name are how long it took. FROM dominates because it had to pull the base image.

Step 5, Verify the image exists

You should see with tag v1 and a size in the tens of megabytes.

Step 6, Run it
removes the container automatically when it stops (keeps your environment clean while experimenting).
maps port 8080 on your host to port 8080 inside the container. Format is.

You should see printed.

Step 7, Reach it from the host

In a second terminal (or a browser):

Expected response:

You just hit a process running inside a container from your host machine. Port publishing is the bridge.

Step 8, Stop the container

Back in the first terminal, press. Because you used, the container is automatically deleted.

Step 9, Change the source, rebuild, observe

Edit app.py. Change the response body:

Now rebuild with a new tag:

Watch the output:

Notice CACHED next to steps 1 and 2. Docker didn't re pull the base image or recreate, it reused what it already had. Only actually re ran, because app.py changed. The total build time dropped from 3 seconds to 0.4 seconds.

This is the cache at work. You'll learn to control it deliberately in L03.

Step 10, Run v2 and confirm

v1 still exists untouched. You now have two versioned images.

Produce the Artifact.

Here is the complete, annotated Dockerfile for this lesson. Copy it, understand each line, then modify it for your own project.

And the companion app, complete and self contained:

The PORT environment variable lets you override the port at runtime without modifying the source, a small taste of the flexibility containers enable.

Pitfalls.

Pitfall 1: Using (or any bare latest).

What happens: Your build is non reproducible. Next week might pull a different Python minor version, silently breaking your app or its dependencies.

The fix: Always pin to a specific tag. You control when you upgrade, and the tag documents your intent.

Pitfall 2: Forgetting and wondering why localhost doesn't respond.

What happens: You run without and then hangs or refuses. The container's port is not exposed to your host by default.

The fix: Remember that EXPOSE is documentation; is the actual bridge.

If you want to find out which ports a running container has published:

The PORTS column will show you exactly what's mapped.

Pitfall 3: Running as root inside the container.

What happens: By default, the process inside the container runs as root. This is a security concern, if the process is compromised, it has root access within the container's filesystem. (L06 covers this in depth.)

The fix for now: Be aware of it. For the purposes of this lesson, it's fine. You'll add USER later.

Pitfall 4: Placing CMD in shell form instead of exec form.

Shell form:
Exec form:

What happens with shell form: Docker wraps the command in. Your Python process becomes a child of the shell, not PID 1. When the container receives a stop signal (SIGTERM), the shell may or may not forward it to Python, causing slow or messy shutdowns.

The fix: Always use exec form (the JSON array) for CMD and ENTRYPOINT. It's a small habit that pays dividends in L09 when you care deeply about graceful shutdown.

Pitfall 5: COPYing everything with and accidentally including secrets.

What happens: copies your entire build context into the image, including, credential files, pycache, and anything else that lives in the directory. Secrets can end up baked into the image and become readable by anyone with image access.

The fix for now: Be explicit, rather than. L04 goes deep on as the systematic solution.

Pitfall 6: Expecting the container to pick up source changes without a rebuild.

What happens: You edit app.py, run the existing container again, and expect the change to be reflected. It isn't. The source was baked in at build time.

The fix: Rebuild the image after every source change. In development you can avoid this with bind mounts  which overlay your local directory into the container at runtime, but that's a runtime workaround, not the production model. The production model is always: change becomes rebuild becomes redeploy.

Pitfall 7: Not reading the build output.

What happens: Beginners often ignore the step by step output and lose the most immediate feedback tool they have. The output tells you exactly which steps ran, which were cached, and where a failure occurred.

The fix: Read every line at first. Notice which steps say CACHED. When something fails, the error appears inline at the step that failed. This output is your primary debugger for build issues.

Pitfall 8: Naming the Dockerfile something other than Dockerfile.

What happens: Docker looks for a file literally named Dockerfile (capital D, no extension) in the build context root. If you name it dockerfile (lowercase) or Dockerfile.txt, the build command won't find it without an explicit flag.

The fix: Stick with the conventional name Dockerfile. If you need multiple Dockerfiles in the same project (for different environments or stages), use or to specify which one.

Terms Used.

Dockerfile
A plain text recipe file containing a sequence of instructions Docker follows to build an image. Conventionally named Dockerfile with no extension.

FROM
The first instruction in any Dockerfile. Declares the base image, the starting filesystem on top of which subsequent instructions operate.

Base image
The image named in FROM. Often an official image from Docker Hub (e.g., ). Provides the OS utilities and runtime your app needs.

WORKDIR
Sets the working directory inside the image for subsequent instructions. Equivalent to but declarative and tracked as a layer.

COPY
Transfers files from the build context (your host machine) into the image filesystem at the specified path.

RUN
Executes a shell command at build time and captures the resulting filesystem state as a new image layer.

ENV
Sets an environment variable available both during subsequent build steps and at container runtime.

EXPOSE
Metadata instruction documenting which port the container's process intends to listen on. Does not publish or open the port.

CMD
Specifies the default command to execute when a container starts. Runs at container start time, not during the build. Only the last CMD in a Dockerfile is used.

Exec form
The JSON array syntax for CMD and ENTRYPOINT. Runs the command directly without a shell wrapper, ensuring cleaner signal delivery.

Shell form
The plain string syntax for CMD and RUN. Wraps the command in. Convenient but has signal delivery drawbacks for CMD/ENTRYPOINT.

Build context
The set of files Docker can access during the build, typically the directory you pass to. Anything outside this directory is invisible to COPY.

Build cache
Docker's mechanism for reusing the result of a previous step when its instruction and inputs haven't changed. Makes subsequent builds much faster. Explored fully in L03.

Tag
A mutable human readable label attached to an image. Format: (e.g., ). If the tag is omitted, Docker defaults to latest.

latest tag
The implicit tag applied when no tag is specified. It means "whatever was most recently built and tagged this way", not necessarily the newest or most stable version.

Port publishing
The flag that maps a host port to a container port, making the container's network service reachable from outside. Format.

Build time vs. run time
Build time: when executes. FROM, RUN, COPY, WORKDIR, ENV, EXPOSE all act here. Run time: when starts a container. CMD and ENTRYPOINT execute here. This distinction is fundamental to understanding Docker's model.

Going Deeper.

You can now produce an image from scratch and run it reliably. The next question is: how do I make it fast?

Right now your build takes a few seconds. For a real app, one with dozens of dependencies, compiled assets, or a full, it can take minutes. The difference between a slow build and a fast one almost always comes down to layer ordering and the build cache.

In L03, Layers and the Build Cache, you will learn:
Why the order of your COPY and RUN instructions determines whether the cache helps or hurts you.
Why followed by should come before, not after.
The difference between ENTRYPOINT and CMD and when to combine them.
Why should always be a single instruction.

The bridge: in this lesson you watched FROM and WORKDIR say CACHED on your second build while re ran. In L03, you learn to design your Dockerfile so that the expensive steps are the ones that cache, and the cheap steps are the ones that re run, turning rebuild discipline into a first class engineering practice.


Part 7. Layers And Caching.

Layers and the Build Cache.
Order matters: placing stable instructions before volatile ones turns slow rebuilds into near instant ones.

Tier: Novice Lesson handle: Reorder a Dockerfile so that dependency installation is cached independently of source changes, then prove it: time a rebuild after a source only edit and show that the dependency install layer was reused from cache.

Intuition.

Picture a stack of transparent acetate sheets, the kind teachers used with overhead projectors. Each sheet adds something to the image beneath it. If you want to change what's on sheet five, you pull it out and replace it, but sheets one through four remain exactly as they were. You slide the new sheet in and you're done.

That is almost exactly how Docker layers work.

When Docker builds an image from a Dockerfile, every instruction (FROM, RUN, COPY, ENV, etc.) produces one new acetate sheet, one layer, stacked on top of all the previous ones. Once a layer has been built, Docker stores it by a content hash. If the instruction and everything that feeds into it are identical on the next build, Docker doesn't re execute anything, it just reuses the cached sheet. If something changes, that sheet gets replaced, and every sheet above it gets replaced too, because they were built on top of a now different foundation.

This has one enormous practical implication: things that change rarely should go near the bottom of the stack; things that change often should go near the top.

In almost every application, the dependency manifest (package.json, requirements.txt, go.mod, pom.xml.) changes far less often than the source code. Yet in a naive Dockerfile, developers routinely write:

This means every time you edit a single line of source code, the layer changes, which busts the cache for, which re downloads the entire internet. Flip those two concerns, copy the manifest first, install, then copy source, and dependency installation is cached across every source only edit. On a project with hundreds of dependencies, this is the difference between a 90 second rebuild and a 3 second one.

What's actually happening.

The union filesystem.

Docker images are built on a union filesystem (OverlayFS on most modern Linux hosts). A union filesystem presents multiple read only directory trees as a single merged view. Each layer is a read only directory tree that records only the files that changed relative to the layer below it. At runtime, Docker adds one more writable layer on top, the container's ephemeral scratch space from L01, and the union filesystem merges everything into a coherent root.

Because each layer stores only a diff, two images that share a common base (same FROM line, same early instructions) share those layers on disk. Your host might have dozens of images that all share the same OS base layer, paying for it in disk space only once.

Content addressed caching.

Docker identifies each layer by a content hash of:
The Dockerfile instruction text itself.
For COPY and ADD, the contents of the files being copied (checksummed from the build context).
The hash of the layer immediately below it.

Because the hash chains down from the base, any change at layer N invalidates the cached hash for every layer from N onward. This is not a bug, it is the only correct behavior for a content addressed system. If you change layer 3, layer 4 was built on top of layer 3, so layer 4's hash is now meaningless.

The build cache in practice.

When you run, the daemon walks through each instruction in order. For each instruction it computes the expected cache key and asks: "Do I already have a layer with this key?" If yes, it prints and moves on. If no (a cache miss), it executes the instruction, stores the resulting layer, and marks all subsequent instructions as cache misses automatically, no further lookups are attempted for the rest of the build, because their hashes are now guaranteed to differ.

This "once busted, always busted for the remainder" rule is why instruction order is so consequential.

Once an instruction misses the cache, every instruction after it misses too, no further lookups are attempted.

What invalidates the cache for COPY.

For COPY instructions specifically, Docker checks the contents of every file and directory being copied. It does not look at timestamps, it checksums the actual bytes. If you touch a file without changing its contents, the layer is still a hit. If you add one character to your, the layer is a miss.

This is also why matters here (covered in depth in L04): if your build context contains files that change on every build, a local log file, a compiled artifact, a directory, those files will bust the cache for any instruction that runs after them, even if you never intentionally modified application code.

CMD vs ENTRYPOINT, and exec vs shell form.

These two instructions define what runs when is executed on your image. They interact in ways that trip up almost everyone the first time.

ENTRYPOINT defines the executable. It is the thing the container is. If your container is a web server, the ENTRYPOINT is the web server binary.

CMD defines the default arguments. If you provide arguments to, they replace CMD entirely but leave ENTRYPOINT alone.

So these three are very different:

With option 3, running will execute, the ENTRYPOINT is preserved, only the CMD argument was replaced.

Exec form vs shell form is the other half of this. Every RUN, CMD, and ENTRYPOINT instruction can be written in one of two forms:

Shell form spawns as the process, and your actual command becomes a child of that shell. This matters critically for signal handling: when Docker sends SIGTERM to ask the container to shut down, it sends the signal to PID 1, the shell. The shell may or may not forward the signal to the child process. Many shells do not. Your application never gets the shutdown signal and Docker force kills it after a timeout.

Exec form bypasses the shell entirely. Your process is PID 1. It receives SIGTERM directly. This is covered in depth in L09, but the rule to internalize now is:
Always use exec form for ENTRYPOINT and CMD. Shell form is convenient for RUN instructions (where signal handling doesn't matter), but it is a trap for ENTRYPOINT and CMD.

There is one additional practical difference: shell form processes environment variable interpolation via the shell ($HOME, etc.). Exec form does not, you get the literal string $PORT if that's what you write. If you need variable expansion in exec form, you have to be explicit, but at that point you've reintroduced the shell, so think carefully about whether you actually need it.

The workflow (copy this).

This workflow builds a simple Node.js app, demonstrates the cache busted naive Dockerfile, then fixes it and proves the improvement.

1. Create a minimal app

package.json:

2. Write the naive Dockerfile (BAD, do not ship this)

3. Time the first build (cold cache)

Note the total time. On a project with real dependencies this will be dominated by.

4. Edit a source file and rebuild

Watch the output. You will see every step execute, no anywhere after the line. The full runs again.

5. Rewrite the Dockerfile (GOOD)

Key changes from the naive version:
isolates the manifest as its own layer.
(preferred over in CI/CD, uses the lockfile, fails if lockfile is out of date) is now cached independently.
copies only source, and sits above the install layer.
ENTRYPOINT + CMD in exec form replaces the single CMD.

6. Build cold, then prove the cache

You should see output like:

The step shows CACHED. The total rebuild time collapses to a few seconds regardless of how large node modules is.

7. Verify the container runs correctly

8. Inspect the layers

This shows each layer, its size, and the instruction that created it. Note how the layer is large (it contains node modules) while the layer is small.

Produce the artifact.

Here is the complete optimized Dockerfile template. Fill in the language specific sections for your project.

The pattern generalizes to any language:

Pitfalls.

Pitfall 1: Copying everything before installing dependencies.

The problem: Any file change in the entire project, including files that have nothing to do with dependencies, will bust the cache.

The fix: Always separate manifest copy from source copy.

Pitfall 2: Using shell form for ENTRYPOINT.

The problem: This runs as. The shell becomes PID 1. When Docker sends SIGTERM, the shell may absorb it without forwarding to node. Your app gets force killed after the stop timeout, potentially corrupting state or dropping in flight requests.

The fix:

Or split ENTRYPOINT/CMD:

Pitfall 3: Putting ENV after COPY.

The problem: ENV instructions create layers. If ENV comes after COPY, changing the ENV value busts the COPY layer (and the install). More subtly, some tools inspect ENV during installation, they need to see it before the install runs.

The fix: Place ENV instructions before the instructions they influence.

Pitfall 4: Treating CMD as immutable.

Developers sometimes expect this to always run. But CMD is just a default. Running will give you a shell instead. If your ENTRYPOINT is the thing that must always run, put it in ENTRYPOINT and use CMD only for default arguments.

The fix: Understand the contract. Use ENTRYPOINT for the executable, CMD for overridable arguments.

Pitfall 5: Forgetting that RUN commands chain state in a single layer.

The problem: The rm runs in a different layer than. The package cache files are written to the install layer and never actually removed from the image, the remove layer just adds a tombstone that hides them from the union filesystem view, but the bytes are still in the lower layer, bloating the image.

The fix: Chain related commands in a single RUN instruction so all side effects happen in one layer.

Pitfall 6: Cache hits on a stale lockfile.

You edit package.json to add a dependency but forget to run locally to update. The build sees a changed package.json, busts the cache correctly, and runs, but fails because the lockfile is out of sync.

The fix: is intentionally strict about this; it will error rather than silently install the wrong versions. Always commit both package.json and together. The same discipline applies to other lockfiles.

Pitfall 7: Relying on as a substitute for good ordering.

disables the cache for the entire build. Some teams run this in CI "to be safe." It works, but it throws away the primary performance benefit of layers. Correct ordering means you only bust the layers that actually changed.

The fix: Fix the Dockerfile ordering. Reserve for diagnosing cache correctness issues, not as a permanent CI flag.

Pitfall 8: Mixing ENTRYPOINT and CMD forms.

The problem: When ENTRYPOINT is shell form, CMD is not appended as arguments, the shell form completely ignores CMD. The behavior is confusing and undocumented feeling.

The fix: Use the same form for both. Exec form for both is the safe default.

Terms used.

Layer
A read only filesystem diff produced by a single Dockerfile instruction. Layers are stacked by the union filesystem to form the complete image view. Each layer stores only what changed relative to the layer below it.

Union filesystem (OverlayFS)
A filesystem driver that presents multiple read only directory trees as a single merged view. Docker uses OverlayFS on most Linux hosts to stack image layers and add a writable container layer on top.

Build cache
Docker's mechanism for reusing previously computed layers. For each instruction, Docker derives a cache key from the instruction text, file contents (for COPY/ADD), and the parent layer's hash. A hit skips re execution; a miss executes and marks all subsequent instructions as misses.

Cache invalidation
The process by which a layer's cache entry becomes unusable. Triggered when the instruction text changes, the files being copied change (for COPY/ADD), or any earlier layer was invalidated. Once busted, all layers above are also busted.

Cache key
The content hash Docker uses to look up a layer in the cache. For RUN instructions this is derived from the instruction string and the parent hash. For COPY/ADD it additionally includes checksums of the copied files.

ENTRYPOINT
The Dockerfile instruction that defines the executable run when a container starts. Not overridable by arguments passed to (only replaceable with ). Should use exec form.

CMD
The Dockerfile instruction that defines default arguments for the container. Completely replaced when arguments are passed to. Works as default arguments to ENTRYPOINT when both are specified in exec form.

Exec form
JSON array syntax for RUN/CMD/ENTRYPOINT (e.g., ). The process is executed directly without a shell, making it PID 1 and ensuring it receives signals correctly.

Shell form
String syntax for RUN/CMD/ENTRYPOINT (e.g., ). Wraps execution in. Convenient for RUN (allows shell features like pipes), but dangerous for ENTRYPOINT/CMD due to signal handling implications.

PID 1
The first process in a Linux process tree. Has special responsibilities: it receives signals sent to the container, and it must reap zombie processes. In exec form, your application is PID 1. In shell form, the shell is PID 1.

Content hash
A cryptographic digest of file contents used by Docker's cache to determine whether files have changed. Unlike timestamps, content hashes are reliable across machines and clocks.

The Node.js equivalent of "install exactly what the lockfile says." Faster than for CI/CD because it does not resolve versions, it fails if is missing or inconsistent with package.json. Preferred over in Dockerfiles.

A command that lists each layer of an image, the instruction that created it, its size, and when it was created. Essential for diagnosing image size and layer structure.

Going deeper.

You now have the core mental model for build performance: layers are cached by content hash, cache busts cascade downward, and instruction ordering is a first class design decision. This is enough to make real world builds dramatically faster.

Two natural extensions follow from here:

The build context is the directory Docker sends to the daemon when you run. You have been COPY ing files from it, but you may not have thought hard about what else is in it. If your build context includes large files, compiled artifacts, secrets, or a directory, those files land in the cache key calculation and slow down the context transfer on every build, even if you never COPY them. L04 addresses this directly: is to the build context what is to version control, and COPY is the instruction you should always prefer over ADD.

Multi stage builds are the next level up. Once you internalize layers and caching, multi stage builds become the natural answer to: "Why is my image 800MB when my app is 10MB?" You build in one stage (with the compiler, test tools, dev dependencies), then copy only the compiled artifact into a minimal final stage that ships nothing but the runtime. That is L05.
Next up, L04: The Build Context and.dockerignore, learn why what you don't copy into an image is just as important as what you do.


Part 8. Build Context And Dockerignore.

The Build Context and.dockerignore.
What you ship to the builder matters as much as what you put in the image: the build context is an invisible performance and security surface that most developers ignore until it bites them.

Tier: Novice Lesson handle: Add a that excludes VCS metadata, local dependency folders, and secrets, then demonstrate the before/after difference in context size and confirm no excluded file landed in the final image.

Intuition.

Imagine you are moving to a new apartment. You hire a moving company and tell them your address. Before the truck even shows up, you have to make a decision: do you pack everything in the house, every drawer, every closet, the dead batteries in the junk drawer, your ex's mail from two years ago, or do you carefully pack only the things you actually need?

Most people moving to a new apartment pack only what they need. But most developers running pack everything.

When you run, the dot is not just a hint about where to find the Dockerfile. It is an instruction to gather every file and directory rooted at that path and send the whole thing to the Docker daemon before a single instruction in the Dockerfile is executed. This bundle is called the build context. The daemon cannot see your filesystem; it can only see what you sent it. That bundle travels across a socket (or a network, if you are using a remote builder), and it lands in a temporary directory the builder uses as its working environment.

The context is not a stream that filters lazily as the Dockerfile runs. It is a full upfront transfer. Every megabyte of node modules, every gigabyte of compiled output, every directory with its years of history, every file with your database password, all of it is transferred immediately, before the first FROM line runs.

The consequences are two fold and they are easy to miss:
Slow builds. A context with a large node modules or a folder can easily run to hundreds of megabytes or more. That transfer happens every single build, even when you changed one line of application code. On a CI machine with a cold cache and a modest connection to the daemon, this turns a 5 second logical change into a 60 second wall clock wait, every time.
Accidental secret leakage. If your, credentials.json, AWS config in, or a private key ends up in the build context, and your Dockerfile contains even a single instruction, those files are now baked into an image layer. They may not be in the final filesystem you think of as "the image," but they live in an intermediate layer. Anyone who pulls that image and inspects its history can extract them.

The file is the fix. It sits next to your Dockerfile and tells the builder which paths to exclude from the context bundle before the transfer begins. Getting it right is one of the highest leverage, lowest effort habits in Docker practice.

What's actually happening.

The context transfer in detail.

When you invoke, the Docker CLI reads the PATH argument, recursively walks the directory tree rooted there, applies any rules it finds, and streams the surviving files as a tar archive to the Docker daemon over the Unix socket at (or to a remote builder endpoint if you are using BuildKit's remote drivers). The daemon extracts the archive into a temporary directory. This extraction is complete before the daemon parses the Dockerfile.

That sequence matters: the daemon cannot retroactively remove files from the context once they have been received. Even if your Dockerfile never references a file, if it was in the context, it was transferred and stored. And if any COPY or ADD instruction is broad enough to pick it up, it will end up in a layer.

Exclusion happens client side, before the transfer, ignored files never reach the daemon at all.

The CLI prints a line like:

That line is the moment of the full transfer. If you see a number in the hundreds of megabytes, you have work to do.

Where.dockerignore is read.

The file must live in the root of the build context, the same directory you pass as PATH to. The Docker CLI reads it before walking the directory tree, so excluded paths are never even included in the tar archive. They do not touch the daemon at all. This is why is a client side filter: it reduces what is sent, not what is stored.

If you pass a different context root (e.g., ), the is still read from the context root, not from wherever the Dockerfile lives. Dockerfile path and context path are independent.dockerignore syntax.

The syntax is a line by line pattern list, similar to but not identical:
Blank lines and lines starting with are ignored.
A leading negates (re includes) a pattern: would include that file even if excluded it.
Patterns match paths relative to the context root.
A pattern without a slash matches any file or directory by that name at any depth: excludes every log file everywhere in the tree.
A pattern with a slash is anchored or relative: excludes files inside but not.
A leading matches any depth: excludes all files at any nesting level.
A trailing means directory only: only excludes the build directory, not a file named build.

One important difference from: the Dockerfile itself and the file are always sent to the daemon regardless of any patterns, because the daemon needs the Dockerfile to run the build. You cannot accidentally exclude your own Dockerfile.

COPY vs ADD.

Both instructions pull files from the build context into the image filesystem. They are not interchangeable.

COPY is explicit and predictable. It takes a source path (relative to the context root) and a destination path (inside the image), and it does exactly one thing: copies the files. No surprises.

ADD does everything COPY does, plus two extras that look like features but are mostly traps:
If the source is a URL, ADD will fetch and extract it. This introduces a network dependency at build time, makes the layer non reproducible (the URL's content can change), and bypasses any caching your might provide. is more explicit and therefore better.
If the source is a local, or file, ADD automatically extracts it at the destination. This is occasionally useful but more often surprising. If you just want the archive in the image without extracting it, ADD will silently do the wrong thing.

The Docker documentation itself recommends using COPY unless you specifically need ADD's auto extract behavior. Stick with COPY as your default. When you need to fetch a remote file, do it explicitly with or, so the intent is clear and the layer's behavior is easy to audit.

How COPY paths are resolved.

COPY sources are always resolved relative to the context root, not relative to your current shell directory, and not relative to the Dockerfile. This trips up people who have a project laid out like:

If they run from, the context root is. Inside the Dockerfile, means, which is correct. But will fail, you cannot escape the context root with. The context is a sealed boundary.

If you need files from outside the Dockerfile's directory, you have two options: either move the build context root higher (run from ), or restructure the project so the Dockerfile's siblings contain everything it needs.

BuildKit and the context.

Modern Docker uses BuildKit as its default build backend. BuildKit is smarter about context transfer: it performs lazy context loading, meaning it only fetches the files that a given build instruction actually needs, rather than transferring everything upfront. This makes even more impactful, because it lets BuildKit skip large excluded directories entirely rather than downloading and discarding them.

Even with BuildKit, the behavior is preserved: excluded files are never available to any COPY or ADD instruction, regardless of the backend's optimization strategy. The security guarantee holds.

The workflow (copy this).

The following steps walk through the full before/after cycle on a Node.js project. Adjust the language specific folder names (e.g., pycache, venv, ) for your stack.

Step 1: Measure your current context size.

From your project root, run:

Or, to avoid a real build entirely, simulate the tar without sending it:

This gives you a baseline in bytes. Note the number. On a greenfield Node.js project that has had run locally, you will commonly see 50, 300 MB just from node modules.

Step 2: Identify the bloat.

List the largest directories and files in your project:

Common culprits:
(Node)
(any project), (Python)
(Rust, Java Maven/Gradle), (compiled output), (secrets), (test output)
files

Step 3: Create or update your.

In the project root (same directory as your Dockerfile), create:

Step 4: Measure again.

Compare to Step 1. A well tuned on a Node.js project typically reduces the context from hundreds of megabytes to low single digit megabytes. That is an order of magnitude reduction in transfer time, and it happens before a single Dockerfile instruction runs.

Step 5: Rebuild and verify excluded files did not land in the image.

Run a build:

Then inspect the image filesystem to confirm no excluded file is present:

If your Dockerfile has and those files are correctly absent from the image, your is working.

Step 6: Audit your COPY instructions.

Review your Dockerfile. Replace any ADD with COPY unless you have a specific reason for the former. Replace with targeted copies where practical:

Targeted COPY lines also interact well with build cache: if you change only, the layer is still cached (covered in L03).

Produce the artifact.

Here is a complete worked example: a Node.js Express API with a proper and Dockerfile.

Project layout:

Dockerfile:

Before, what sends:

After:

That is approximately a 4,000x reduction in context size for a project whose actual source is only tens of kilobytes. The build that took 45 seconds to start (due to context transfer on a CI machine) now starts in under a second.

Verification, confirm is not in the image:

Verification, confirm is not in the image:

Pitfalls.

Pitfall 1: with no.

This is the most common mistake and the most dangerous. A bare copies literally everything in the context, including, private keys, and. If you push this image to a registry, any collaborator can pull the image and extract those files from the layers with standard tools.

Fix: Always have a before you write. Better still, consider whether you actually need or whether targeted copies (as shown above) are more appropriate.

Pitfall 2.dockerignore in the wrong place.

If you put next to the Dockerfile but run from a different directory, and the Dockerfile is specified via, the must still be in the context root, the directory you pass as the final argument.

Fix: Always co locate with the context root you pass to, not necessarily next to the Dockerfile.

Pitfall 3: Forgetting node modules (or equivalent).

It is common to run locally, then forget that node modules exists and will be sent. The Dockerfile installs dependencies cleanly, but the 200 MB local node modules still inflates every context transfer.

Fix: Add node modules (or venv, target, etc.) to. The image should install its own dependencies from the manifest files, that is the whole point of.

Pitfall 4: Secrets in intermediate layers.

Suppose you have a build step that needs a private key to pull from a private registry or a secret npm token. You might be tempted to do:

This does not work. The instruction creates a layer. Even after creates a subsequent layer that removes the file, the first layer still exists and is still inspectable. The secret is permanently embedded in the image history.

Fix: Use BuildKit's mount for build time secrets. This passes the secret as a temporary file that is never committed to a layer:

And build with:

The is available during the RUN but is not written to any layer. It never enters the image.

Pitfall 5: Over excluding with wildcards.

Aggressive patterns like or can accidentally exclude source files your Dockerfile needs. A that excludes too much will cause confusing COPY failures at build time ("no such file or directory in build context").

Fix: Be explicit about what you want to exclude rather than starting from "exclude everything and add back." The additive exclusion pattern (exclude known bad directories) is safer than the allowlist from scratch pattern (exclude then re include with ) for most projects.

Pitfall 6: Using ADD when COPY is sufficient.

ADD with a URL source introduces a remote fetch at build time. The content of that URL can change without the Dockerfile changing, which breaks cache reproducibility. ADD with a local archive silently extracts it, which may produce a different directory structure than you expect.

Fix: Use COPY by default. Use ADD only when you explicitly need the auto extract behavior with a local archive, and add a comment explaining why.

Pitfall 7.git is huge and always present.

Git repositories accumulate history. A mature project can have a directory of several hundred megabytes. Unlike node modules, is invisible until you run, and developers rarely think to check it.

Fix: should be in every file, always, for every project. There is no build scenario where you need VCS metadata inside an image (if you need the commit hash at runtime, inject it as a build argument: and ).

Terms used.

Build context
The directory tree that the Docker CLI packages as a tar archive and sends to the builder daemon before any Dockerfile instruction runs. Specified by the PATH argument in. Everything in the context is available to COPY and ADD instructions; everything outside it is not.

Context transfer
The act of sending the build context from the client to the daemon. Printed as "Sending build context to Docker daemon N bytes." It happens entirely upfront, before the first Dockerfile instruction is parsed by the daemon.

A file placed at the context root that lists path patterns to exclude from the build context before transfer. Excludes are applied client side, so ignored files never touch the daemon.

COPY
A Dockerfile instruction that copies files or directories from the build context into the image filesystem. Explicit, predictable, and the correct default for moving local files into an image.

ADD
A Dockerfile instruction that extends COPY with two behaviors: automatic URL fetching and automatic tar archive extraction. Recommended only when those extras are specifically needed; use COPY otherwise.

Context root
The directory passed as PATH to. All context relative paths in the Dockerfile (COPY source paths, ADD source paths) are resolved relative to this root. You cannot reference files above the context root.

Build argument (ARG)
A variable passed at build time via. Useful for injecting non secret build time values (like a git commit SHA) without embedding them as files in the context.

BuildKit secret mount
A mechanism  that provides a secret file to a single RUN instruction without committing it to any image layer. The correct way to use credentials during a build.

Intermediate layer
Every RUN, COPY, and ADD instruction creates a new layer in the image. Files added in earlier layers persist in the layer history even if later layers remove them. Secrets must never enter any layer.

Negation pattern
A line in beginning with that re includes a previously excluded path. Useful for broad excludes with targeted exceptions (e.g., exclude but re include package.json).

Going deeper.

Verify the impact with: Run to see every layer, its size, and the instruction that created it. This is your primary tool for auditing what ended up in the image and how much space each decision costs.

Understand layer caching more deeply: This lesson focused on what gets sent to the builder; L03 covered how the builder decides whether to use a cached layer or rerun an instruction. The two topics interact directly: a well tuned means the context hash changes only when your actual source changes, not when node modules gets a new symlink. Stable contexts mean more reliable cache hits.

(BuildKit): A BuildKit specific flag that copies files as an independent layer that can be cached and mounted without invalidating the layers above it. Worth understanding once you are comfortable with multi stage builds and want to push caching further.

The mount in depth: BuildKit's secret mount system is worth a dedicated study session. Beyond npm tokens, it covers SSH agent forwarding, secret files for pip private indexes, and other credential types that must be present during a build step but absent from the final image.

Next, Multi Stage Builds (L05): Now that you understand what enters the build context and what ends up in layers, you are ready for the most powerful image size technique: compiling your application in one image and copying only the output artifact into a separate, minimal image. Multi stage builds let you leave the compiler, the build tools, and all the intermediate debris behind, shipping an image that contains only what needs to run, not everything needed to build.


Part 9. Multi Stage Builds.

Multi Stage Builds.
Leave the toolchain behind: build in a heavy stage, copy only the artifact into a lean final stage, and shrink your image by an order of magnitude.

Tier: Intermediate Lesson handle: Convert a single stage image that ships its entire toolchain into a multi stage build whose final image contains only the runtime and the compiled/bundled artifact, and show the resulting image size drop.

Intuition.

Imagine you're baking a wedding cake. You need industrial mixers, specialty pans, a piping kit, a kitchen scale, bags of flour and sugar, and a half dozen other tools just to make the thing. But the guest doesn't want the kitchen. They want the cake.

A single stage Docker build is like wrapping up the entire kitchen along with the cake and shipping it to the wedding. The guest receives a 400 pound crate when all they needed was a three tiered dessert.

Multi stage builds let you use the kitchen fully, then carefully slide just the cake into a small, elegant box for delivery.

The "kitchen" in software terms is the compiler, the build system, the test runner, the Node.js development toolchain, the Go standard library sources, the Rust cargo cache, all the scaffolding required to transform source code into a runnable artifact. At runtime, none of that scaffolding executes. It just sits in the image, bloating every pull, every push, every vulnerability scan, and every layer that a downstream image inherits.

Multi stage builds solve this with a simple observation: a Dockerfile can have more than one FROM instruction, and each FROM starts a fresh image. You can a previous stage to pull files across, but none of the intermediate layers from that stage follow. Only the bytes you explicitly copy arrive in the final image.

What's Actually Happening.

Multiple FROM Instructions.

When Docker's builder encounters a second FROM statement, it does not continue the previous image. It starts a completely new base. Layers from the previous stage are retained in the build cache on the host, but they are not part of any image that gets tagged or pushed unless you explicitly that stage (more on that later).

A typical file looks like:

The clause is optional but strongly recommended. It gives the stage a stable name you can reference in and flags. Without it, you reference stages by zero based index, which breaks silently if you insert a new stage above.

COPY from.

The key instruction that moves artifacts between stages is:

accepts either the stage name (builder) or its numeric index. When the builder resolves this, it reaches back into the layer cache for that named stage and extracts the specified path. Only those specific bytes land in the current stage's layer. The 800 MB of compiler toolchain that produced them stays behind.

can also reference a completely external image, not just a stage in the same file:

This pulls TLS certificates from a public Alpine image into your runtime stage without making Alpine your base. Useful but easy to misuse, stick to named stages for your own build artifacts.

What "leaving layers behind" really means.

From L03 you know that every instruction in a Dockerfile adds a layer. When you start a new FROM, you start a fresh layer stack. The final image's layer graph contains only the layers built up from the last FROM (or the targeted FROM), plus the base layers of that stage's base image.

The build cache on the host machine still holds the builder stage's layers, which is why incremental rebuilds are fast, Docker does not re run if the package files haven't changed. But when you push the tagged final image to a registry, only the runtime stage's layers travel over the wire.

How BuildKit handles this.

Modern Docker uses BuildKit as its default builder. BuildKit is smarter than the classic builder: it analyzes the dependency graph between stages and only builds stages that are actually needed by the target. If you have three stages but the final image only depends on stage two's output, stage three is never executed. This matters for complex Dockerfiles with many auxiliary stages (e.g., a test stage you run separately via ).

BuildKit also parallelizes independent stages. If two stages share the same base but have no dependency on each other, BuildKit builds them concurrently. For large codebases with separate frontend and backend build stages this can meaningfully cut wall clock build time.

The Workflow (copy this).

Work through these steps in order. By the end you will have converted a bloated single stage image to a lean multi stage one and measured the difference.

Step 1, Establish a baseline with a single stage build.

Start with a Go application (Go is ideal for demonstrating this because the compiled binary is self contained, making the contrast stark). Create the following files:

main.go

go.mod

Dockerfile.single (the before)

Build it and record the size:

Note the size. On a standard golang base image this is typically several hundred megabytes, the full Go toolchain, the standard library sources, the build cache infrastructure, none of which your HTTP handler needs at runtime.

Step 2, Write the multi stage Dockerfile.

Dockerfile (the after)

Two things to notice, this is Docker's empty base. Zero packages, zero shell, zero OS layers. The only thing in the final image is the binary itself (and anything else you explicitly COPY in)., disables cgo, producing a statically linked binary that has zero shared library dependencies. This is what makes viable for Go. Other languages require at least a minimal OS layer (see Pitfalls).

Step 3, Build and compare.

Compare the sizes side by side. For a trivial Go binary you will typically see the final image in the single digit megabytes, sometimes under 10 MB versus several hundred MB for the single stage version. The ratio depends on how much you compiled, but an order of magnitude reduction is common.

Step 4, Verify it runs.

Step 5, Run a specific stage with target.

The builder stage is perfectly runnable and useful for debugging:

tells Docker to stop building after the named stage and tag that intermediate image. Use this in CI to run tests inside the builder stage before promoting the final runtime image.

Produce the Artifact.

Here is a generalizable multi stage template for three common language families. Study each, then adapt the one matching your project.

Go, static binary into scratch.

Key flags:
removes local filesystem paths from the binary (good for reproducibility and not leaking your build machine's path structure)
go.mod + go.sum copied first, run before source, maximizes layer cache reuse

Node.js, build bundle, then copy to clean runtime.

Three stages here: deps installs only production dependencies, builder installs everything and runs the build, runtime takes only the production node modules and compiled output. The devDependencies (TypeScript, ESLint, test runners, bundler) never touch the final image.

Python, compiled bytecode into a lean base.

concentrates the packages into a single directory, making them easy to copy wholesale into the runtime stage. strips the compiler and build headers while retaining the Python interpreter.

Pitfalls.

Forgetting that has no shell.

contains nothing, no sh, no bash, no ls, no. This means:
You cannot use shell form, there is no shell to invoke
You cannot for debugging
Any binary that calls getpwuid or reads at startup may crash

Fix: For Go, ensure and that your binary does not need system calls dependent on libc. For everything else, use or (see L06) instead of.

Copying the wrong files with COPY from.

A common mistake is copying a directory when you meant a file, or getting the path wrong:

Fix: Be explicit with source paths. After building, inspect the builder stage interactively with (if it has a shell) or use + to verify what's at the path you intend to copy.

Shipping build secrets in an intermediate stage.

Even though the final image does not contain the builder stage's layers, if you pass secrets as ARG or ENV in the builder stage and those values are sensitive, they remain in the build cache on the host and in any image you push with. The multi stage boundary does not sanitize secrets baked into intermediate layers.

Fix: Use (BuildKit secret mounts) to inject credentials at build time without writing them into any layer. Covered in L06.

Breaking the cache by ordering COPY wrongly.

This is a repeat of the L03 lesson but it bites especially hard in multi stage builds where build times are already long. Copying all source files before installing dependencies means every source change invalidates the dependency install layer.

Fix: Always copy manifests (package.json, go.mod, requirements.txt, Gemfile, pom.xml) first, install dependencies, then copy the rest of the source.

Using with a stage index instead of a name.

If you insert a new stage (say, a dedicated deps stage) above the builder, the index shifts and you silently copy from the wrong stage.

Fix: Always name your stages with AS and reference them by name.

Assuming is only for debugging.

is a first class CI pattern. Many pipelines build to run the test suite inside the full dev environment, then build the final image  only if tests pass. The two calls reuse the same layer cache, so you don't pay to re run or twice.

Node.js: forgetting that node modules must match the runtime OS.

If you run in a Debian based builder and copy node modules to an Alpine runtime, native modules compiled against glibc will crash because Alpine uses musl.

Fix: Make the builder and runtime base the same OS family. The simplest fix: use as both the builder and runtime, or explicitly reinstall native modules in the runtime stage using.

Terms Used.

Multi stage build
A Dockerfile that contains more than one FROM instruction. Each FROM starts a new stage with a fresh layer stack. Earlier stages exist as build time scaffolding; only the final stage (or the stage) produces the tagged image.

Stage
The sequence of instructions starting at one FROM and ending immediately before the next FROM (or at the end of the file). Each stage has its own filesystem, its own layer history, and optionally a name assigned with AS.

The clause on a FROM instruction that assigns a human readable name to a stage. Used in and.

A variant of the COPY instruction that sources files from a named or indexed build stage (or an external image) rather than the build context. The primary mechanism for moving artifacts between stages.

A flag to that stops the build after a specified stage and tags that intermediate image. Used to run tests inside the builder environment or to produce debug images.

Docker's empty base image, literally nothing. No OS, no shell, no libc. The smallest possible starting point for statically linked binaries.

A Go build environment variable that disables cgo, producing a statically linked binary with no shared library dependencies. Required for Go binaries that run in.

A Go compiler flag that strips local filesystem paths from the compiled binary. Improves reproducibility and avoids leaking the build host's directory structure.

Static linking
Compiling a binary such that all library code it depends on is bundled inside the binary itself, rather than resolved at runtime from the host OS's shared library files. Necessary for images.

BuildKit
Docker's modern, default build backend. Supports parallel stage execution, dependency aware stage skipping, secret mounts, and cache mounts. Activated automatically in recent Docker versions.

Distroless
A family of minimal base images (from Google) that contain only the runtime (e.g., a JVM or the Python interpreter) with no shell, no package manager, and no other OS tooling. A middle ground between and a full OS image like Alpine. Covered in L06.

Going Deeper.

What to study next.

Layer mechanics in the final image. Run on your freshly built multi stage image and compare it to. Notice how dramatically the layer count and total size drops. Then run and look at the RootFS.Layers array, those are the cryptographic digests of every layer in the final image. This gives you a concrete mental map of what "leaving layers behind" actually means in the image manifest.

BuildKit cache mounts. Multi stage builds help enormously, but the builder stage still re downloads dependencies if the cache layer is cold (e.g., on a fresh CI runner). The next tool is, which persists specific directories (like, or ) across builds without baking them into a layer. Combined with multi stage builds, this makes even full rebuilds fast.

Examining image contents without running. lets you inspect the layer tarballs of any image without running it. For security and auditing this is invaluable, you can verify that the compiler binary does not appear in the final image's layers.

Testing the pattern in a real CI pipeline. Set up a GitHub Actions workflow (or any CI) where runs your test suite, and (no target) only runs if exit code is 0. This pattern, test inside the build environment, promote only on green, is one of the most reliable ways to enforce that your CI environment matches your production image.

Bridge to L06.

Multi stage builds solve the size problem, you've evicted the toolchain. But the runtime base you land on still matters. as your runtime stage brings in hundreds of packages you don't need, each carrying its own CVE exposure. The next rung is about choosing a minimal, pinned base image, running your process as a non root user, and making image scanning a mandatory gate in your build pipeline, so that what you ship is not just small, but hardened.


Part 10. Image Size And Security.

Minimal, Non Root, Scanned Images.
Smaller and safer go together: Pick a minimal pinned base, run as a dedicated non root user, keep secrets out of every layer, and scan before you ship.

Tier: Intermediate Lesson handle: Harden an image: switch to a minimal pinned base, add a dedicated non root user that the process runs as, ensure no secret is embedded in any layer, run a vulnerability scan, and triage the findings into fix now vs. accept with reason.

Intuition.

Picture two apartments in the same building. The first is a fully furnished show flat: every room is stocked, every appliance is plugged in, the junk drawer has batteries, scissors, old receipts, and a master key for the building. The second apartment is a studio that was move in cleaned: one bed, one chair, a kettle. If a burglar breaks into the show flat they have tools, persistence, and a master key within arm's reach. If they break into the studio they find almost nothing to work with.

Your Docker image is an apartment. Every package, shell binary, compiler, and credential you ship into it is a tool a compromised process, or its attacker, can pick up. An image that starts from, installs a dozen build tools, runs as root, and bakes in a cloud credential from a build argument is the show flat. An image that starts from a distroless base, drops the non root app user, has no shell at all, and passes secrets at runtime via environment variables is the studio.

The goal of this lesson is to teach you how to build the studio: a minimal, pinned, non root, secret free image that you verify with a scanner before it ever reaches a registry.

This is not about paranoia. It is about reducing the blast radius of a future compromise. A container running as root with a shell available can trivially pivot to the host through a kernel exploit or a misconfigured mount. A container running as uid 10001 with no shell and a read only filesystem turns that same exploit into a dead end.

What's Actually Happening.

The surface area problem.

Every package installed in an image is a potential CVE. A typical based image might carry thousands of packages, init systems, cron daemons, text editors, libraries for features your app will never use. Each one has its own history of vulnerabilities. The fewer packages you ship, the smaller the set of CVEs that can ever apply to your image.

This is not hypothetical. Vulnerability scanners regularly find critical CVEs in base images from perfectly respectable sources. Those CVEs live in packages that have nothing to do with your application. Removing the packages removes the CVEs.

Layers are permanent.

You learned in L03 that a Docker image is a stack of read only layers. Here is the implication that bites people: a file added in one layer and removed in a later layer still exists in the earlier layer, and the earlier layer is present in the final image. A scanner, a determined attacker, and anyone with can read it.

This means you cannot fix a secret leak by deleting it in a subsequent RUN. If you in layer 5 and in layer 6, the secret is still in layer 5 forever. The only safe options are: never add it in the first place, or squash the entire image (which has its own costs and is usually not the right tool).

UID 0 is special inside a container and sometimes outside it.

A container process runs as whatever user the image declares in its USER instruction. If there is no USER instruction, the default is root, UID 0. Inside the container namespace, that is the full root user. If the container filesystem is bind mounted to a host path (which is common for development and for some production patterns), files written by that process are owned by UID 0 on the host. More critically, certain kernel vulnerabilities, misconfigurations in container runtimes, or escape via volume techniques are only exploitable by a process that is already root. A non root process cannot take advantage of them.

Running as a dedicated non root user with a specific UID and GID is therefore a meaningful defense in depth layer, not a cosmetic checkbox.

Base image flavors and their real tradeoffs.

The Docker ecosystem has converged on a handful of minimal base image families. Understanding their tradeoffs is essential to choosing correctly.

Debian slim (, etc.): A standard Debian environment with the documentation and locale packages stripped. Has apt, bash, sh, and the standard POSIX toolchain. Easiest to debug and extend. Still carries more packages than the alternatives.

Alpine Linux: Musl libc instead of glibc, busybox instead of GNU coreutils. Extremely small. Some compiled binaries, particularly Python native extensions and anything that assumes glibc behavior, either will not run at all or will run differently. Debugging inside Alpine with unfamiliar busybox tools is an acquired skill. Alpine has historically had fewer CVEs in the base OS layer, though this gap has narrowed as Debian slim has become more aggressive about backporting fixes.

Distroless (Google's family, Chainguard's family): No shell, no package manager, almost nothing that is not required for the runtime. These images are not built by layering packages onto a base, they are assembled from curated package lists using tools like apko. A distroless image containing only a Java runtime or a Go binary is genuinely small and has a dramatically smaller CVE surface. The tradeoff: you cannot into a running container and poke around, because there is no shell to exec. For production this is a feature. For debugging it requires running a side car debug container.

Scratch: The empty base. and then COPY your statically compiled binary. Works beautifully for Go programs compiled with. The resulting image contains exactly one file. Completely impractical for anything that has a runtime dependency.

Pinning: tags vs. digests.

is a tag. Tags are mutable. The maintainer can push a new image to that tag tomorrow, and your next build will silently pick it up. For local development this is usually fine. For production it introduces non determinism that can hide regressions, introduce new vulnerabilities, or break builds without a clear cause.

A digest pin looks like this:

That SHA 256 refers to a specific immutable manifest. It will never point to anything else. Builds that use a digest pin are bit for bit reproducible from the base image forward. The cost is that you must deliberately update the pin when you want to pick up new base image patches, which is actually a feature: updates become explicit and auditable.

A practical middle ground many teams use is to pin by digest in the CI/CD pipeline (which builds release artifacts) and allow mutable tags in local development Dockerfiles (where iteration speed matters more than reproducibility).

Vulnerability scanning.

A scanner ingests the image's layer contents, extracts the package database and installed versions, and cross references them against public CVE databases (the NVD, OS specific security advisories like Debian Security, Alpine secdb, etc.). The output is a list of vulnerabilities with severity ratings and, crucially, whether a fixed version is available.

The two most commonly used scanners in CI/CD pipelines as of this writing are Trivy (open source, fast, easy to run as a container or install as a binary, supports many image formats and also scans IaC and filesystem paths) and Grype (open source, produced by Anchore, similar capability). Many registries, GitHub Container Registry, Amazon ECR, Docker Hub, also have built in scanning that runs automatically on push.

A critical vulnerability with a known fix is a ship blocker. A critical vulnerability with no fix yet (common for OS level libraries between the disclosure date and the patch date) requires a triage decision: can you mitigate it at a different layer, or do you document it as accepted with a reason and a review date?

The Workflow (copy this).

This workflow takes you from an existing intermediate image through the full hardening sequence. Start from the multi stage Dockerfile you produced in L05 or adapt any working Dockerfile.

1. Identify your current base and measure the starting point

Write down the image size and CVE count by severity. This is your before state.

2. Switch to a minimal base

Open your Dockerfile's final stage. If it currently reads something like or, change it to the appropriate minimal variant:
Python app: or
Go app: (after building with )
Java app:
Node app: or distroless Node

Rebuild and re measure. You will typically see a dramatic size reduction and a significant CVE count drop at this step alone.

3. Pin the base image to a digest

Retrieve the current digest for the tag you chose:

Or use for a richer view. Update your FROM line to include the suffix.

Keep the tag as well for human readability, Docker uses only the digest when both are present:

4. Clean up packages in the same RUN layer

If you install packages in the final stage (sometimes unavoidable), install and clean in one RUN command so the cache is never written to a layer:

For Debian/Ubuntu based:

For Alpine:

The flag on Alpine and the on Debian both prevent the package index from being stored in the layer. The flag on Debian prevents recommended but not required packages from piling in.

5. Create and switch to a non root user

Add these instructions to your final stage, before the CMD or ENTRYPOINT:

On Alpine, groupadd/useradd are replaced by addgroup/adduser:

On distroless images, users are pre declared. Chainguard images run as non root by default and document the user in their READMEs. Check the image documentation.

6. Audit your layers for secrets

Before building, grep your Dockerfile for anything that could carry a secret:

Also check any files or scripts that get COPY'd in. If you find secrets:
Move them to runtime environment variables (passed via at time or via your orchestrator's secret management).
If you need secrets at build time (rare but real, e.g., fetching from a private package registry), use Docker BuildKit's mount, which makes the secret available to a RUN instruction without writing it to any layer.

Verify your (from L04) excludes, credential files, and local configuration. Rebuild and inspect:

Read every layer. Ask: "Does the command in this layer touch anything sensitive?" If you see a token or password in the history output, you have a layer that must be rebuilt from scratch, not patched.

7. Build the hardened image and scan it

A real Trivy report is a table you triage row by row, not a pass/fail signal:

The two fixed rows are ship blockers, bump the package or base image and rescan. The row is your accept with reason candidate: log the CVE ID, why curl is unreachable by your app's code paths, and a date to re check.

8. Triage the findings

For each HIGH or CRITICAL finding:
Is there a fixed version available? If yes: update the relevant package or base image, rebuild, rescan. This is a ship blocker until resolved.
Is there no fix yet? Document the CVE ID, the affected package, the reason it must stay, and a review date. This is an accepted risk, not ignored risk.
Is the vulnerable package something your application actually uses? Many OS level CVEs exist in packages that are present in the image but completely unreachable by your app. The scanner cannot always know this, but you can reason about it.

Establish a policy, even informally, about what severity gate blocks a release. A common starting point: CRITICAL with a fix available always blocks; HIGH with a fix available blocks unless documented with a reason; everything else is tracked and reviewed on a schedule.

Produce the Artifact.

Below is a complete hardened Dockerfile for a Python web service. It uses multi stage build (from L05), a pinned slim base, non root user, clean package install, and no secrets in any layer. Fill in the digest for the actual tag you want to use.

Key points to notice:
The same pinned digest appears in both FROM instructions. If they differed you would have two separate bases to track.
gcc and exist only in the build stage. They never reach the final image.
sets ownership in the same layer as the copy, avoiding a separate that would double the layer size.
appears after all filesystem setup is done. Instructions after USER run as that user, so you cannot install system packages after this line without sudo, which you should not have.
DATABASE URL and API KEY are not in the Dockerfile. They arrive at container startup via or an orchestrator secret.

Pitfalls.

Pitfall 1: Cleaning the package cache in a separate RUN.

Wrong:

Why it's wrong: The first RUN creates a layer that permanently contains the package cache. The second RUN creates a new layer where it's gone, but the original layer with the cache still exists in the image. The image is not actually smaller.

Fix: Do the install and the cleanup in a single RUN command joined with.

Pitfall 2: Secrets as build ARGs.

Wrong:

Why it's wrong: ARG values appear in. Even if you never ENV the value, it is embedded in the layer metadata. Anyone who can pull the image can read it.

Fix: Use BuildKit's mount for secrets needed at build time:

Build with:

The secret is available to that RUN command and only that command. It is never written to any layer.

Pitfall 3: Assuming Alpine is always smaller and safer.

Alpine is often smaller, but not always. A Python application that relies on compiled native extensions (numpy, cryptography, psycopg2, etc.) will typically need to compile those extensions from source on Alpine because pre built wheels assume glibc. The compilation requires a C compiler and development headers, which wipes out the size advantage and introduces new packages. The resulting image can easily be larger than a slim Debian image that installs the pre built wheel directly.

Fix: Benchmark. Build with both Alpine and slim, measure the final size and the CVE count. The right choice depends on your specific dependency set. For pure Python apps, Alpine is usually a clear win. For apps with many native extensions, slim is often better.

Pitfall 4: USER at the wrong point in the Dockerfile.

Wrong:

Why it's wrong: After, all subsequent RUN commands execute as that user, which has no sudo access. The will fail with a permission error.

Fix: Complete all system level setup before the USER instruction. The USER line is a line in the sand: everything above it is setup, everything below it is the application's operating context.

Pitfall 5: Owning files as root then switching to non root.

Wrong:

Why it's wrong: COPY without defaults to UID 0 (root). When the container runs as appuser, it cannot write to, and if your application writes log files, uploads, or SQLite databases to its own directory, it will crash at runtime.

Fix: Use to set ownership at copy time, or add before the USER switch. The approach is preferred because it does not create an intermediate layer with root owned files.

Pitfall 6: Ignoring CVEs because the scanner output is overwhelming.

On your first scan of an unhardened image the output can be hundreds of lines. The instinct to dismiss it as noise is understandable and dangerous.

Fix: Filter immediately to CRITICAL and HIGH with a fix available. That is your actual work queue. Everything else is background noise you can triage on a regular cadence. gives you exactly this view.

Pitfall 7: Forgetting to pin the base image in CI.

Your Dockerfile has a digest pin, but your CI pipeline builds with using the same Dockerfile. Looks fine. However, if someone updates the Dockerfile locally, tests with a tag, and commits the tag instead of the digest, the next CI build picks up a new unreviewed base image.

Fix: Make digest pinning part of your code review checklist and add a CI lint step (or a simple grep in the pipeline) that fails if a FROM line contains a tag without a digest.

Terms Used.

Surface area, The set of code, packages, and capabilities present in an image that could be exploited if the container were compromised. Smaller images have smaller surface areas.

Distroless, A class of base images that contain only the language runtime and its direct dependencies, with no shell, package manager, or OS utilities. Associated with Google's project and Chainguard's ecosystem.

Musl libc, The C standard library implementation used by Alpine Linux, as opposed to glibc (GNU C Library) used by Debian, Ubuntu, Red Hat, and most other Linux distributions. The two are not fully compatible, which is why some native binaries compiled for glibc will not run on Alpine.

Digest pin, A FROM directive that references a specific image by its immutable SHA 256 content hash rather than a mutable tag. Guarantees that every build starts from exactly the same base image.

CVE (Common Vulnerabilities and Exposures), A publicly disclosed security vulnerability with a standardized identifier (e.g., CVE 2024 12345), severity score, and often a description of affected versions and available fixes.

Trivy / Grype, Open source container image vulnerability scanners. Both cross reference image contents against public CVE databases and produce severity rated reports.

BuildKit mount, A Docker BuildKit feature that exposes a secret to a single RUN instruction via a temporary in memory filesystem mount, without writing the secret value to any image layer., An flag that prevents Debian's package manager from installing packages that are merely recommended by the requested package, rather than strictly required. Significantly reduces the number of packages installed.

(Alpine), An flag that prevents Alpine's package manager from writing the package index to disk, keeping the layer size minimal.

UID / GID, User ID and Group ID: numeric identifiers for users and groups in Linux. Containers running with UID 0 are running as root. A non root user should be assigned a specific UID above 10000 to avoid collisions with system accounts., A command that prints the layers of an image with the command that created each layer, including ARG values, useful for auditing what ended up in which layer.

Blast radius, The scope of damage that a successful compromise can cause. A root container with a full shell and network access has a large blast radius. A non root container with no shell and minimal network access has a small one.

Going Deeper.

The hardened single container image you have built here is a foundation, not a destination. The next challenge is connecting containers to each other and to persistent storage, because real applications are never a single process, and state that lives only in a container's ephemeral writable layer disappears the moment the container stops.

Study next:
Linux capabilities: Even a non root container may have capabilities like NET BIND SERVICE (binding to ports below 1024) or SYS ADMIN granted by the container runtime. gives you surgical control. Kubernetes Pod security contexts expose the same levers.
Read only root filesystems: mounts the container's root filesystem as read only. Combined with explicitly writable tmpfs mounts for and log directories, this eliminates an entire class of attacks that depend on writing executables to the filesystem.
Seccomp and AppArmor profiles: Seccomp filters restrict which system calls the container process is allowed to make. Docker ships a default seccomp profile that blocks the most dangerous calls. Custom profiles can be tighter. This is the layer below capabilities and above the kernel.
SBOM (Software Bill of Materials): Tools like syft can generate a machine readable inventory of every package in your image. An SBOM lets you answer "are we affected by this new CVE?" across your entire fleet in seconds rather than rebuilding and rescanning.
Chainguard and sigstore/cosign: Chainguard's images are built with a minimal by construction toolchain and signed with sigstore/cosign, giving you cryptographic proof of image provenance in addition to size and CVE benefits.

Bridge to rung 7: A hardened image that runs in complete isolation is safe but not useful. Real services need to read and write data that outlasts the container, and they need to find each other by name without hardcoding IP addresses. Rung 7, Persistence and Networking, teaches you how Docker volumes and bind mounts handle state, how user defined networks enable service discovery, and why the distinction between EXPOSE and matters when you open a port to the world.


Part 11. Volumes And Networking.

Persistence and Networking.
Containers talk and containers forget, unless you teach them otherwise: connect containers by name on a user defined network and attach a named volume so state survives a recreate.

Tier: Advanced Lesson handle: Run two containers on a user defined network so one resolves the other by name, attach a named volume to persist one service's data across a container recreate, and prove the data survived by destroying and re running the container.

Intuition.

Picture a hotel. Every room is self contained: fresh towels, fresh mini bar, no trace of the previous guest. Check out, check in, the room resets. That's a container's filesystem by default. It has exactly one writable layer added on top of the read only image, and when the container is removed, that layer is thrown away. Docker calls this the union filesystem: the container sees one coherent view of all the image layers plus its own writable scratch space on top, but nothing in that scratch space survives the container's death.

Now add two things to the hotel metaphor:
A safe deposit box in the lobby, valuables you check in never disappear, even if you switch rooms or the hotel burns down your old room. That's a named volume: Docker manages it on the host outside any container's lifecycle.
An internal phone system where you dial by room name, not room number, you say "connect me to the database room" and the hotel switchboard figures out the current number. That's Docker's user defined bridge network with built in DNS: containers resolve each other by the name they were given at run time, not by IP address (which can change on every restart).

Every production system you will ever build needs both. Data that lives only inside a container is data waiting to be lost. Services that find each other by hard coded IP are fragile the moment anything restarts. This lesson makes both problems go away.

What's actually happening.

The container filesystem stack.

When Docker creates a container from an image, the kernel's overlay filesystem (OverlayFS on most Linux hosts) mounts all the image layers as a read only lower directory and adds a single writable upper directory on top. Reads fall through to whichever layer owns the file. Writes go into the upper layer using copy on write: the first write to any file copies it from the image layer into the writable layer, then modifies it there. Deletes are implemented by placing a "whiteout" entry in the upper layer.

The upper layer lives at a path deep inside on the host. When you run, Docker deletes that directory. All accumulated state, log files, database pages, uploaded files, anything, is gone.

Mounts punch through this stack. A volume or bind mount tells OverlayFS: for this specific path inside the container, bypass the union filesystem entirely and use this host side directory instead. Writes go directly to the host, reads come directly from the host. The container lifecycle has zero effect on that data.

Three kinds of mounts.

For production persistence, named volumes are almost always the right answer. They decouple your data lifetime from both the container lifetime and your host directory layout. They can be backed up, moved to a volume plugin, and inspected with. Bind mounts work beautifully for development because you can edit files on the host and the container sees changes instantly, but they tie your container to a specific host path and create file ownership friction when the container runs as a non root user.

Networking: the default bridge problem.

Every container you have run so far attached itself to a network called bridge (also called docker0). The default bridge has one big limitation: it provides no DNS. Containers on the default bridge can reach each other only by IP address, and IPs are assigned dynamically at creation time. If you restart a container, its IP may change. That means hard coding IPs is fragile, and there is no built in name resolution to save you.

The fix is a user defined bridge network. When you create a network with, Docker enables its embedded DNS server for that network. Every container on the network is registered by its flag (and by any you specify). Another container on the same network can open a TCP connection to and Docker's DNS will resolve db to the correct container IP, even after a restart.

The embedded DNS is per network and scoped. A container on network A cannot resolve names from network B. This is a security feature: services are isolated by default, and you explicitly connect a container to a network to grant it access.

Name based discovery survives restarts because the lookup happens fresh each time, not because the IP is stable.

Port publishing vs. exposure.

There is a widespread confusion between two related but distinct concepts:
EXPOSE in a Dockerfile / flag, this is documentation. It does nothing at the network level. It tells humans (and tools like Compose) which ports the service uses, but does not make those ports reachable from outside Docker's network.
(publish), this actually opens a port on the host's network interface and forwards traffic into the container. Without, the port is unreachable from outside.

Within a user defined network, all ports are reachable between containers without publishing. If your web container needs to talk to your database container on port 5432, you do not publish 5432 to the host at all, you just put both containers on the same user defined network and open a connection to from the web container. Publishing 5432 to the host would be a security mistake: it would make your database reachable from outside the machine.

You only publish a port when something outside Docker needs to reach it, a browser hitting your web server, a developer's psql client connecting to a dev database, a load balancer forwarding traffic to your app.

Volume ownership and the non root user.

This is the most common advanced pitfall. From rung 6 you learned to run containers as a non root user. Named volumes are created by Docker as root owned by default. When your non root process tries to write to the volume mount point, it gets.

There are two clean solutions:
Use a numeric UID that matches the volume ownership. In your Dockerfile, chown the intended mount point directory to your app user, then make the directory exist. Docker will use the directory's permissions as the seed when it initializes a new named volume. Specifically: if the image has the mount point directory owned by UID 1001, and Docker creates a fresh named volume to mount there, Docker copies the directory's ownership from the image into the volume. This is called volume initialization from the image.
Use an entrypoint script that chowns the mount at startup. Run briefly as root, fix permissions, then exec the real process as the app user. This works for pre existing volumes that were created with wrong ownership.

The initialization from image approach is cleaner. The entrypoint script is more robust against volumes created externally or populated by backup restores.

The workflow (copy this).

Work through these steps in order. By the end you will have a Redis container persisting its data to a named volume and a simple client container that finds Redis by name on a user defined network, and you will prove the data survived a complete container destruction.

Step 1: Create the user defined network.

Verify it exists:

You should see with driver bridge.

Step 2: Create a named volume.

Inspect it to see where Docker will store it on the host:

Note the Mountpoint field, that path on your host is where the data will live.

Step 3: Run Redis on the network, attached to the volume.

Breaking this down, this is the DNS name other containers will use to reach it., joins our user defined network., mounts the named volume at, which is where Redis writes its RDB snapshot., tells Redis to save to disk if at least 1 key changed in the last 60 seconds. Without this, Redis is in memory only and the volume would be empty.

Step 4: Write a key into Redis.

Use a one shot client container on the same network. Because it's on, it can resolve redis by name:

You should see OK.

Read it back to confirm:

You should see.

Step 5: Force Redis to flush to disk, then destroy the container.

Redis's means it flushes every 60 seconds if there's a dirty key. For this exercise, trigger an immediate save with BGSAVE:

Wait a moment, then destroy the Redis container completely:

The container is gone. If the data were stored in the container's writable layer, it would be gone too. But the volume still exists, verify:

Step 6: Re create the Redis container from scratch.

Same command as Step 3, same network, same volume:

Step 7: Prove the key survived.

You should see again. The container died; the data did not.

Step 8: Inspect the network to see who's on it.

Look for the Containers section. You will see the Redis container listed with its IP and its name. Any other container you run with would appear here and could resolve redis by that name.

Step 9: Clean up.

Note that requires the volume to be unused (not mounted by any running container). This is intentional: Docker protects you from accidentally deleting data that is in use.

Produce the artifact.

Here is a self contained shell script that encodes the full workflow above. Save it as, it, and run it end to end:

Run it. The final line should be. If it is, you have demonstrated, not just read about, the two most important properties of production container operation: state that outlives containers, and services that find each other by name.

Pitfalls.

Pitfall 1: Writing data inside the container and wondering why it disappeared.

Symptom: You run a database, insert records, stop and rm the container, start a new one, all the records are gone.

Cause: No volume was mounted. All writes went into the container's writable layer, which deletes.

Fix: Always attach a named volume to any path the database or app writes persistent data to. Check the image's documentation for which path it uses, Redis uses, Postgres uses, MySQL uses. Mount that path.

Pitfall 2: Using the default bridge and wondering why DNS does not work.

Symptom: You try to connect from one container to another using a hostname and get or.

Cause: Both containers are on the default bridge network, which has no DNS.

Fix: Create a user defined network with and start all containers with. DNS resolution by container name works automatically.

Pitfall 3: Publishing every port "to be safe".

Symptom: You add to your database container even though only your web container (also in Docker) needs to reach it. Now your database is reachable from your host's loopback interface (and potentially from other machines on the network).

Cause: Misunderstanding that published ports are for external access only.

Fix: If only Docker containers need a port, do not publish it. Put the containers on a shared user defined network. Container to container traffic within the network needs no port publishing.

Pitfall 4: Permission denied when a non root container writes to a volume.

Symptom: Your container runs as UID 1001, but the volume mount is owned by root. The process crashes with EACCES or immediately on startup.

Cause: Docker creates new volumes as root owned. Your non root user cannot write to them.

Fix (preferred): In your Dockerfile, create the mount point directory and chown it to your app user before the final USER instruction. Docker will use this ownership to initialize a fresh named volume:

Fix (for pre existing volumes): Add a brief root phase entrypoint that fixes ownership, then re execs as the app user:

( is a minimal setuid helper common in Alpine based images. The equivalent on Debian based images is gosu.)

Pitfall 5: Bind mounting a host directory and hitting ownership problems in development.

Symptom: You bind mount your project directory into a container for local development. The container process, running as a non root user, cannot write to the mounted files, or it writes files that come out owned by an unexpected UID on the host.

Cause: UIDs are matched numerically between host and container. If your host user is UID 1000 and the container user is UID 1001, they do not share ownership, even if both are called "appuser."

Fix: Match UIDs explicitly. Set the container's app user UID in the Dockerfile to match your host user's UID. Alternatively, in pure development scenarios, run the container with to run as your exact host UID. For production, use named volumes (not bind mounts) and let Docker manage ownership.

Pitfall 6: Connecting to a container before it is ready.

Symptom: Your client container starts immediately after your server container and tries to connect, but the server process has not finished initializing and the connection is refused.

Cause: Being on the same network means DNS resolution succeeds from the first moment the server container exists and is registered. It does not mean the process inside is ready to accept connections.

Fix: Build retry logic into your client's startup. Use a loop with or a similar readiness probe before attempting real operations. This is also what healthcheck in Compose solves, but at the orchestration layer. The lesson here: DNS resolves, but process readiness is separate from container existence. This theme deepens in rung 8 (Compose) and rung 9 (signals and PID 1).

Pitfall 7: Forgetting that is permanent.

Symptom: You run to clean up, realize later the database on that volume had data you needed.

Cause: Volume deletion is not recoverable. Docker does not ask for confirmation.

Fix: Treat volume deletion with the same respect as on a directory full of user data. Before deleting a production volume, take a backup. The standard pattern is to spin up a throwaway container that mounts the volume and tars the contents to stdout, piped into a file on the host:

Terms used.

Union filesystem (OverlayFS)
The kernel mechanism that presents multiple read only image layers and one writable container layer as a single coherent directory tree. Writes use copy on write semantics; the image layers are never modified.

Writable container layer
The thin, mutable layer added on top of the read only image layers when a container is created. It is the only part of the container filesystem that changes at runtime, and it is deleted when the container is removed.

Named volume
A Docker managed persistent storage unit, stored under Docker's data root on the host (typically ). Its lifetime is independent of any container. Created with or automatically on first use in a flag.

Bind mount
A mount that maps a specific host filesystem path directly into a container path. The host path must exist. Useful for development; couples the container to a particular host layout.

tmpfs mount
A mount backed by host RAM, never written to disk. Data vanishes when the container stops. Used for secrets that must not touch disk, or for high speed scratch space.

Volume initialization from image
When Docker creates a fresh named volume and mounts it at a directory that already exists in the image, Docker copies the directory's contents (including ownership and permissions) into the new volume. This is the mechanism that lets you pre seed volume ownership from the Dockerfile.

User defined bridge network
A Docker network created with, using the bridge driver. Unlike the default bridge, it provides built in DNS: containers on the network resolve each other by container name.

Embedded DNS
The DNS resolver Docker runs internally for user defined networks. When a container on the network opens a connection to a hostname, Docker intercepts the DNS query and resolves it to the IP of the container with that name (or alias) on the same network.

Port publishing
The act of forwarding a port on the host's network interface into a container. Syntax. Required for anything outside Docker to reach a container. Not needed for container to container communication on a shared network.

EXPOSE
A Dockerfile instruction (and runtime flag) that documents which ports a container listens on. Does not publish the port; has no effect on reachability. Consumed by Docker Compose and tooling as metadata.

Network alias
An alternative DNS name for a container on a network, set with. Allows a container to be reachable under multiple names, or for a name to be shared by multiple containers (Docker will round robin DNS responses). Useful for service name abstraction.

chown
The Unix command to change file ownership. In a Dockerfile context, used to set the owner of directories that will become volume mount points, so that a non root process can write to them.

/ gosu
Minimal Unix utilities for switching the running user inside an entrypoint script. More correct than shell su for container use because they replace the shell process rather than spawning a child, ensuring the real process is PID 1 in the resulting exec chain.

Going deeper.

Backup and restore patterns for named volumes. The tar over container pattern shown in the Pitfalls section generalizes into a robust backup strategy. Study it: piped to a local file (or S3 via the AWS CLI in a different container) is the foundation of most container native backup schemes.

Volume drivers. Docker's volume plugin API allows storage backends beyond the local filesystem, NFS mounts, cloud block storage (AWS EBS, GCP Persistent Disk), distributed storage (Ceph, GlusterFS). In orchestrated environments you will encounter these as StorageClass objects in Kubernetes. The mental model you learned here, volumes decouple data from containers, is identical.

Network drivers beyond bridge. The bridge driver is for single host networking. host (Linux only) removes network isolation entirely, giving the container the host's network stack directly. overlay is the driver for multi host networks used by Docker Swarm and Kubernetes. The concepts of isolation, DNS, and port publishing carry over; only the scope changes.

and. You can attach a running container to an additional network, or remove it from one, without restarting. This is useful for debugging: you can temporarily put a diagnostic container onto a production service's network to inspect traffic, then remove it.

Healthchecks as a readiness gate. Pitfall 6 above points at the gap between "container exists" and "process is ready." The HEALTHCHECK Dockerfile instruction and the healthcheck key in Compose let you define a probe command that Docker runs periodically. Only containers that pass their healthcheck are considered healthy. Rung 8 shows how Compose uses this to sequence startup. Rung 9 explains why getting signals right matters just as much as getting readiness right.

The next rung, Compose, is where this all becomes declarative. Instead of a shell script of flags, you will write a single compose.yaml file that captures your network, volumes, services, healthchecks, and startup order in one version controlled artifact. Everything you learned about, and maps directly onto Compose keys. The translation is close to mechanical, which means the concepts from this lesson are load bearing for everything that follows.


Part 12. Docker Compose.

Multi Container Apps with Compose.
One file, one command: Compose turns a pile of flags into a declarative, version controlled stack you can reproduce anywhere.

Tier: Advanced Lesson handle: Write a Compose file for an app plus its datastore: define both services, wire them on the implicit network with healthcheck gated startup, persist the datastore on a named volume, and bring the whole stack up and down with single commands.

Intuition.

Imagine you are setting up a restaurant kitchen for the first time. You need a grill station, a prep station, a fridge, and a dishwasher. You could assemble each station by reading the manual out loud to a helper one step at a time, "plug this in, connect that hose, set temperature to X." That is what writing a chain of commands feels like. It works, but it is tedious, error prone, and impossible to hand to someone else without writing a small novel of instructions.

Compose is the kitchen blueprint. One document that says: here are the stations, here is how they connect, here is where the cold storage lives, and here is the order in which things come online. You hand it to anyone, they run one command, and the kitchen assembles itself identically every time.

More concretely: a modern web app rarely runs as a single container. It is an application server talking to a database, maybe a cache in front of that, maybe a background worker pulling from a queue. Each component is a separate container. Without Compose, you start them by hand in the right order, remember to put them on the same network, remember to pass the right environment variables, remember to mount the right volume for the database. You forget one thing and everything breaks silently. With Compose, all of that intent lives in one file that you commit alongside your code.

The mental shift: a Compose file is not a script that does things sequentially. It is a declaration of a desired state. You describe what you want, these services, this network, this volume, and Compose figures out what to create or update to get there. This is the same declarative mindset you will encounter again in Kubernetes and every other orchestrator.

What's actually happening.

The Compose file is a schema, not a script.

A (or compose.yml, current tooling accepts both) is a YAML document that describes four top level kinds of things:
services, each service maps to one or more running containers. A service specifies its image (or build context), environment variables, port mappings, volume mounts, and dependencies.
volumes, named storage units that exist independently of any container's lifecycle.
networks, virtual networks containers are attached to.
configs / secrets, externalized configuration blobs (more relevant in Swarm mode, but the primitives exist here too).

When you run, Compose reads this file, computes what already exists (from a previous up), and applies only the delta. Running up twice is safe, it does not double create anything.

The default network.

Every Compose project automatically gets a single user defined bridge network named, where is derived from your directory name (or overridden with the flag). Every service defined in the file is attached to this network unless you explicitly configure otherwise.

This matters for one practical reason: service name DNS. On a user defined bridge network, Docker's embedded DNS resolver makes each container reachable at the name of its Compose service. If you define a service named db, every other container in the same Compose project can reach it at the hostname db. No IP addresses. No discovery service. This is the single biggest ergonomic win Compose provides over naked.

depends on controls start order, not readiness.

This is the most commonly misunderstood part of Compose, so it deserves its own sub section.

When you write:

Compose ensures that the db container is started before app. That means the db process has been launched. It does not mean:
the database has finished initializing its data directory
the database is accepting connections
the database has loaded your schema
the database is healthy in any meaningful sense

It just means the process started. For many datastores, initialization takes several seconds after the process starts. If your application tries to connect the moment it boots, it will fail.

The fix is healthchecks. A healthcheck is a command Compose (or Docker) runs repeatedly inside the container to probe whether it is genuinely ready. When you combine depends on with a, Compose will wait until the dependency reports a healthy status before starting the dependent service. This is the correct way to express "wait until the database is ready."
is what turns "started" into "actually gates on this."

Three conditions exist in current Compose:
service started, the default; just wait for the container to start
service healthy, wait until the healthcheck reports healthy
service completed successfully, wait until the container exits with code 0 (useful for database migration jobs)

Named volumes and data persistence.

By default, a container's writable layer is ephemeral: it disappears when the container is removed. For a database, that means every followed by up starts with a blank slate, all your data is gone.

Named volumes solve this. You declare a volume at the top level of the Compose file:

And mount it into the database service:

The named volume postgres data is managed by Docker, not by your container. It survives. It is only removed when you explicitly pass to down, or run. This means your development database persists across restarts, which is what you almost always want.

Environment variables and.env files.

Hardcoding credentials in a Compose file is a bad habit. Compose supports two cleaner patterns:

Variable substitution: Reference shell variables or file values with syntax. Compose automatically reads a file in the same directory as the Compose file.

Your file:

The file should be in. It is for local development values only.

env file directive: You can also point a service at one or more files of pairs:

Both patterns are common. The distinction is that with substitution gives you per variable control and lets you mix in literal values alongside substituted ones, while is a blunt "load everything from this file.", down, and logs.

The everyday command set is small:

One subtlety: does not remove volumes unless you pass. This is intentional and protective. If you want a truly clean slate, no data, no state, always add.

The workflow (copy this).
Identify your services. List every process your app needs: the application itself, the database, a cache, a worker, etc. Each becomes one Compose service.
Decide what persists. Which services have state that must survive container restarts? Those get named volumes.
Author the Compose file. Start with services, then add volumes and any explicit network declarations at the bottom. Declare healthchecks on stateful services before wiring depends on conditions.
Extract secrets into.env. Replace any hardcoded passwords or tokens with references. Create a file for local values and add it to. Commit a with placeholder values so teammates know what variables are required.
Bring the stack up. Run (without the first time so you can watch startup logs). Verify that all services reach the running state and that the app can actually talk to the database.
Test teardown and re creation. Run, then again. Confirm that data in named volumes survived.
Verify full wipe works. Run and up again. Confirm the application initializes cleanly against an empty datastore.
Commit the Compose file and.env.example. The Compose file is infrastructure as code. It belongs in version control alongside your application code.

Produce the artifact.

Below is a complete, annotated Compose file for a web application backed by PostgreSQL. Read every comment, each one explains a decision, not just the syntax.

And the companion file (never commit this, commit instead):

To run the full stack:

Pitfalls.
Trusting depends on without healthchecks.

Symptom: The app container starts, immediately tries to connect to the database, gets "connection refused," crashes, and the whole stack comes up broken.

Why: depends on without a condition only guarantees the database process started. PostgreSQL takes several seconds to initialize its data directory on first boot. Your app is faster than that.

Fix: Add a healthcheck block to the database service and use in the app's depends on. The app will wait until PostgreSQL is genuinely accepting connections.

Bonus fix: Even with healthchecks, write your application startup to retry database connections with exponential backoff. Compose healthchecks are a startup ordering tool; your app should tolerate transient connectivity blips at any point during its lifecycle.
Publishing the database port to the host unintentionally.

Symptom: Your local PostgreSQL port is exposed on, accessible from any machine on the network.

Why: There is a difference between expose and ports, makes the port reachable inside the Compose network only. Other services can connect. The host cannot., publishes the port to the host interface. Anyone who can reach your machine can reach the database.

Fix: Use expose for the database service. Only publish with ports if you have a specific reason to reach the database from outside Docker (for example, to connect a GUI client like DBeaver or TablePlus from your host). When you do publish, bind to for local only access.
Forgetting that leaves volumes intact, and being surprised.

Symptom (version A): You run down and up and your data is gone. You thought named volumes would survive.

Actually, data does survive a plain down. The surprise usually goes the other way:

Symptom (version B): You run thinking you are just cleaning up containers, and you delete a volume that had weeks of local development data.

Fix: Understand the three levels of teardown:
down, removes containers and the default network. Volumes survive., removes containers, networks, and named volumes. Destructive and irreversible., removes a specific volume by name.

Be deliberate. If you want to preserve data, use plain down. If you want a true clean slate, use, and know that you are intentionally wiping persistent state.
Hot reload mounts left in for production.

Symptom: Your production image works locally but ships with node modules or src mounted from the host, or the mount silently fails in CI, causing mysterious runtime errors.

Why: The pattern used for local hot reload ties the container to a path on the host filesystem. In CI, staging, or production there is no matching host path. At best the mount silently shadows the code you built into the image. At worst the container crashes.

Fix: Compose supports multiple override files. Keep a base compose.yml without host mounts, and a compose.override.yml (which Compose automatically merges when present) that adds the development volume mount. Developers get the hot reload experience; production like environments use only the base file.
Not pinning image versions.

Symptom: works fine on your machine, fails with a mysterious error two weeks later on a colleague's machine, because the latest tag of the base image changed.

Fix: Pin to a specific tag in. Use, not. Verify the exact current tag on Docker Hub and check it into the Compose file. Unpin intentionally when you want to upgrade, then re pin.
Secrets in the Compose file itself.

Symptom: You grep your git history and find database passwords committed in plain text inside.

Fix: Never put secret values directly in the Compose file. Always use substitution with a file that is d. For production workloads, go further: use Docker secrets (Swarm) or your orchestrator's secret management system. The Compose file should be safe to commit. The file should never be.
The project name collision.

Symptom: You run in two different directories that happen to have the same directory name. Networks and volumes conflict, containers overwrite each other.

Why: Compose derives the project name from the parent directory by default. Two projects in directories both named app will share the project name app, and their resources will collide.

Fix: Set the project name explicitly with the flag or the COMPOSE PROJECT NAME environment variable in the file:

Or at invocation time:

Terms used.

Compose file ( / compose.yml): A YAML document describing a multi container application as a set of services, volumes, and networks. The canonical input to the CLI.

Service: A named unit in a Compose file that maps to one container (or multiple replicas in Swarm mode). A service specifies the image, build context, environment, ports, volumes, and dependencies for that component.

Project: The logical grouping Compose creates for all resources (containers, networks, volumes) that belong to a single Compose file invocation. Named after the directory by default.

Default network: The user defined bridge network Compose automatically creates for every project, named. All services in the project are attached to it and can reach each other by service name.

Service name DNS: The resolution of a service's name to its container IP address inside the Compose network. Allows containers to connect to rather than needing to know an IP address.

depends on: A Compose directive that controls the startup order of services. Without a condition, it only guarantees the dependency started, not that it is ready. Use with for proper readiness gating.

Healthcheck: A command Docker runs periodically inside a container to determine whether it is healthy. Defined with test, interval, timeout, retries, and start period. Compose uses health status to gate service healthy dependencies.

Named volume: A Docker managed storage unit with a name that persists independently of any container. Declared under in a Compose file and mounted into services. Survives; removed by.

expose: A Compose (and Dockerfile) directive that documents which ports a container listens on, making them reachable inside the Compose network but not on the host.

ports: A Compose directive that publishes a container port to the host, making it reachable from outside Docker.

Variable substitution: The use of in a Compose file to inject values from the environment or a file. Keeps secrets out of version controlled files.

file: A file of pairs in the same directory as the Compose file. Compose reads it automatically. Should be in. A with placeholder values should be committed instead.: The command that creates and starts all services defined in the Compose file, applying only the delta from the current state.: The command that stops and removes containers and the default network. Named volumes survive unless is passed.

compose.override.yml: An optional second Compose file that Compose automatically merges with the base file. Conventionally used to add development only configuration (hot reload mounts, exposed ports) without modifying the base file.

Going deeper.

You have declared a working multi service stack, wired healthcheck gated startup, persisted your datastore, and learned where depends on stops and application level retry logic must begin. That is the complete Compose mental model for local development.

The natural next question is: what happens when the container is running but something goes wrong during its lifetime? A SIGTERM arrives because a deploy is rolling out, a scale down is happening, or the orchestrator is evicting the pod. Does your process handle it gracefully, finish in flight work, and exit cleanly, or does it die mid request and leave data in an inconsistent state?

That is the subject of rung 9: Lifecycle, Signals, and PID 1, where "it runs" becomes "it runs correctly under an orchestrator," and you learn why exec form, init processes, and SIGTERM handlers are not optional in production.


Part 13. Lifecycle Signals Pid1.

Lifecycle, Signals, and PID 1.
Graceful shutdown: make a container drain in flight work and exit cleanly when told to stop, instead of being killed mid flight.

Tier: Expert Lesson handle: Make a container shut down gracefully: ensure the app is PID 1 (or run under an init), handle SIGTERM to drain and exit cleanly within the stop grace period, and demonstrate that an in flight unit of work completes instead of being killed mid flight.

Intuition.

Imagine you run a small diner. One afternoon you decide to close early. You flip the sign to "Closed" and lock the front door. A reasonable staff knows what that means: finish the plate that is already on the grill, hand it to the customer, clear the table, and then leave. They do not drop the plate on the floor and sprint out the back.

Now imagine your staff are wearing noise canceling headphones and never saw you flip the sign. After thirty seconds of no response you cut the power. Every plate hits the floor.

That is the difference between a container with graceful shutdown and one without.

Docker's stop mechanism is the sign flip: it sends SIGTERM to the process, waits a configurable grace period, and then sends SIGKILL if the process has not exited. The grace period is your window to finish the plate. Whether your app even receives the sign flip depends entirely on two things: whether it is running as PID 1, and what form the Dockerfile's CMD/ENTRYPOINT instructions use.

Get both right and deploys, scale downs, and rolling updates become graceful. Get either wrong and you are always cutting the power.

What's actually happening.

The container lifecycle.

A container moves through a defined set of states:
Created, image layers are assembled, a writable layer is added, network and mount configuration is attached. No process is running yet.
Running, the entrypoint process is alive. This is the only state where your application is doing work.
Paused, the kernel cgroup freezer has suspended all processes; they are frozen in memory but not killed. Used by /. Rare in practice.
Stopped (exited), the entrypoint process has terminated. The writable layer and metadata still exist on disk; you can inspect logs, copy files out, even restart it.
Removed, cleans up the writable layer and metadata. Once here, the container is gone.

The transition you care most about is Running becomes Stopped. That is what triggers, and it is where graceful shutdown either happens or does not.

A container is in exactly one of these states at any moment; only Running is where your application does work.

What actually does.

When you run (or an orchestrator decides to terminate a container), Docker:
Sends SIGTERM to the process at PID 1 inside the container.
Waits up to the stop grace period (default 10 seconds; configurable with or the STOPSIGNAL + Compose keys).
If the process has not exited by then, sends SIGKILL, which cannot be caught or ignored, the kernel terminates the process immediately.

SIGKILL is the floor drop. Everything still in memory, database transactions, in flight HTTP requests, partially written files, vanishes. Your job is to finish your work and call before the SIGKILL lands.

PID 1 and why it is special.

Inside a Linux process namespace (which Docker uses for isolation), PID 1 has a unique status in the kernel:
Signal defaults are suppressed. The kernel does not deliver default signal actions to PID 1 unless the process has explicitly installed a handler for that signal. This means if your app does not explicitly trap SIGTERM, and it happens to be PID 1, the signal is silently dropped. The app keeps running. Docker waits. SIGKILL lands.
Zombie reaping. When any process in the namespace exits, it becomes a zombie until its parent calls wait. Normally init (PID 1) reaps orphan zombies, processes whose parents exited before them. If your app is PID 1 and it never calls wait, zombie processes accumulate, leaking PIDs and eventually breaking the namespace.

A typical Node.js server, Python web app, or Java service is not written to handle either of these PID 1 responsibilities. That is fine, you should not have to patch your app code. But you do have to ensure it either: (a) runs as PID 1 in exec form so signals arrive correctly and you have added a SIGTERM handler, or (b) runs under a lightweight init that handles both duties on its behalf.

Exec form vs shell form: the signal delivery trap.

This is the most common source of silent graceful shutdown failures.

Shell form:

Docker translates this to:

Your container has two processes: PID 1 is, and your Node process is a child. When SIGTERM arrives, it goes to. The shell does not forward signals to its children. Node never sees SIGTERM. The grace period expires. SIGKILL kills the shell, which also kills Node, abruptly.

Exec form:

Docker passes this array directly to execve. There is no shell wrapper. Your Node process is PID 1. SIGTERM arrives directly. If you have registered a SIGTERM handler, it fires. You drain and exit cleanly.

The exec form array syntax (double quoted JSON array, no shell interpolation) is the correct default for CMD and ENTRYPOINT in production images. Shell form has its place, variable substitution in RUN steps, for example, but never in the final CMD/ENTRYPOINT of a production image.

Same signal, same grace period, the CMD form alone decides whether it ever reaches your code.

ENTRYPOINT + CMD together.

A quick reminder of how the two instructions compose, because the interaction matters for signal delivery:

These merge into. PID 1 is node. Good.

PID 1 is. Bad. Do not do this in production images.

The practical rule: if you need a startup wrapper script (setting env vars, running migrations before the server starts), write the script and exec into your app at the end. The exec syscall replaces the shell process with your app, making your app PID 1.

Without exec at the end, the shell stays as PID 1 and your app is a child that will never receive SIGTERM.

Writing a SIGTERM handler.

The application side of graceful shutdown is a SIGTERM handler that: stops accepting new work, finishes in flight work, releases resources (database connections, file locks), and exits with an appropriate code.

Node.js example:

Python (with signal module):

Go (using context and os/signal):

The Go method is purpose built for this: it stops the listener, waits for active requests to complete, then returns.

The init process solution: tini.

If you do not want to patch your application (maybe it is a third party binary, or your language runtime has complicated signal semantics), run it under a lightweight init process. tini is the canonical choice, it is a minimal init that:
Registers signal handlers and forwards all signals to the child process group.
Reaps zombie processes.
Exits with the child's exit code, so container exit codes remain meaningful.

tini is so widely used that Docker ships it built in. You can activate it without installing anything:

Or in Compose:

When is set, Docker injects tini as PID 1. Your app runs as a child of tini, signals are forwarded correctly, and zombie reaping is handled automatically. This is the right default for apps that do not explicitly manage PID 1 duties themselves.

You can also install tini directly in the image if you need it without runtime flags (common in Kubernetes where you cannot easily set ):

The separator tells tini to exec everything after it as the command. tini is PID 1; Node is its child; SIGTERM arrives at tini and is forwarded to Node.

Restart policies.

A container's restart policy governs what Docker does when the entrypoint process exits. There are four options:

Setting a restart policy is not a substitute for graceful shutdown. If your app crashes mid request every time SIGKILL lands and then restarts, you have a loop of data loss, not resilience. Fix the graceful shutdown first; use restart policies to recover from genuine unexpected crashes.

In Compose:

Healthchecks as lifecycle inputs.

A HEALTHCHECK instruction tells Docker how to probe whether the running container is actually healthy. The result feeds the container's health status (starting, healthy, unhealthy), which orchestrators (Swarm, Kubernetes via its own probes) use to route traffic and schedule restarts.

The flags, how often to run the check., how long a single check attempt may take before it is considered failed., grace window after container start during which failures do not count toward the retry limit (useful for slow starting JVM apps)., how many consecutive failures mark the container unhealthy.

In Compose, the depends on / pattern from L08 relies on this healthcheck status to sequence startup. The lifecycle implication: if your healthcheck probe returns unhealthy during a graceful shutdown (because you have already stopped accepting new connections), that is fine and expected, the container should exit cleanly a moment later.

The stop grace period.

You can configure the SIGTERM to SIGKILL window in three places, from lowest to highest specificity:

Dockerfile (applies to every run of this image, unless overridden):

This instruction can change which signal Docker sends first. Most of the time SIGTERM is correct; some apps (nginx, for example) prefer SIGQUIT for graceful shutdown. Check your application's documentation.:

Compose:

Choose a grace period that is longer than your worst case in flight request. A web API with a 5 second max request timeout might need 10, 15 seconds of grace to be safe. A batch worker processing 2 minute jobs might need 150 seconds, and that is fine, as long as you are deliberate about it.

The default 10 seconds is almost always too short for anything but the simplest stateless apps.

The workflow (copy this).

Here is the end to end procedure for making a containerized service shut down gracefully. Work through it in order.

1. Confirm your CMD/ENTRYPOINT is exec form.

Open your Dockerfile. Any CMD or ENTRYPOINT destined for production must look like a JSON array:

If you have a startup wrapper script, ensure the last line is.

2. Verify PID 1 at runtime.

Start the container and inspect what PID 1 actually is:

If PID 1 is or, you have a shell form CMD. Fix it before proceeding.

3. Add (or verify) a SIGTERM handler in your application.

Add the handler code appropriate to your language (see examples above). The handler should: stop the listener, drain in flight requests, release DB connections, and call. Install a safety net timeout that exits slightly before the grace period expires.

4. Test signal delivery manually.

If the curl request fails or you see SIGKILL in the logs, the handler is not working.

5. Add or install tini if needed.

If your app cannot easily register a SIGTERM handler (legacy code, third party binary), add to your or to your Compose service, or install tini in the Dockerfile as shown above.

6. Set an appropriate stop grace period.

Measure your worst case request/job duration. Set stop grace period in Compose (or in docker run) to that duration plus a comfortable buffer. Update STOPSIGNAL if your app uses a non default shutdown signal.

7. Add a HEALTHCHECK.

Implement a endpoint in your app that returns 200 only when the app is ready to serve traffic.

8. Set a restart policy.

In Compose, add (for daemons) or (for workers where a clean exit means "done"). Do not use always for batch workers, they will restart after completing successfully.

Produce the artifact.

Below is a complete, copy ready example: a Node.js HTTP server that handles SIGTERM gracefully, packaged with the correct Dockerfile and Compose configuration.

server.js:

Dockerfile:

compose.yml:

Demonstration procedure:

If you see "Work complete" from curl and "exiting cleanly" in the logs, graceful shutdown is working.

Pitfalls.

Pitfall 1: Shell form CMD, signals go to /bin/sh and die.

puts a shell at PID 1. SIGTERM hits the shell. The shell has no default handler for it. Your app never knows. Docker waits, gives up, and SIGKILL lands.

Fix: Always use exec form JSON arrays for CMD and ENTRYPOINT in production images.

Pitfall 2: Wrapper script without exec, same shell trap problem.

You switched to a wrapper script thinking that solved it:

Without exec, the shell is PID 1 and your app is a child. Signals still do not reach it.

Fix: The last meaningful line of any wrapper script must be (or whatever your binary is). exec replaces the shell process in place; your app inherits PID 1.

Pitfall 3: Grace period shorter than actual work duration.

You set but your worker processes jobs that take 8 seconds. Every graceful stop becomes a SIGKILL after 5 seconds, dropping the job.

Fix: Measure your worst case work unit duration. Set the grace period to that plus a generous buffer. For long running batch jobs this might be minutes, that is acceptable and deliberate.

Pitfall 4: The app calls exit(0) immediately on SIGTERM without draining.

You handle the signal, but you exit without waiting for active connections to finish. In flight requests see a connection reset.

Fix: Call (or the equivalent in your framework) and only process.exit inside the callback. The callback fires after all active connections finish.

Pitfall 5: Zombie accumulation because PID 1 does not reap.

Your app spawns child processes (worker threads, shell commands via exec) and those children exit. Without a PID 1 that calls wait, their process table entries linger. Over time this can exhaust the PID namespace.

Fix: Use tini (either flag or installed in the image). tini reaps zombies automatically.

Pitfall 6: SIGTERM handler is asynchronous and a bug prevents it from resolving.

Your drain code has a bug, maybe it awaits a database call that hangs. The handler fires but never finishes. SIGKILL still lands.

Fix: The safety net timeout inside your SIGTERM handler is critical. It must fire before Docker's SIGKILL. Make it and call unconditionally when it fires. This is your circuit breaker.

Pitfall 7: on a batch worker.

The worker completes its job and exits with code 0. immediately restarts it, now it has no job, maybe loops, maybe errors, maybe consumes resources pointlessly.

Fix: Use for workers that exit cleanly when finished, or manage them with a proper job queue and do not rely on restart policy for job dispatch.

Pitfall 8: Trusting depends on alone for readiness, then being surprised by shutdown order.

This is the mirror of the startup problem from L08. On, Compose sends SIGTERM to all services roughly simultaneously. If your API tries to write to the database during its drain phase, but the database container has already exited, the drain fails.

Fix: In Compose, depends on does not control teardown order. Design your drain logic to tolerate upstream unavailability (e.g., flush to local disk or queue if DB is gone) and keep grace periods shorter for downstream services than for upstream ones.

Terms used.

PID 1, The first process in a Linux process namespace. It has special kernel treatment: signals with no registered handler are silently dropped (not the default kill behavior), and it is responsible for reaping zombie child processes by calling wait.

SIGTERM, Signal number 15. The standard "please exit" signal. Can be caught and handled by the application. Docker sends this as the first step of.

SIGKILL, Signal number 9. Sent by the kernel; cannot be caught, ignored, or blocked. Immediately terminates the process. Docker sends this after the stop grace period expires if the process has not exited.

SIGINT, Signal number 2. Sent by Ctrl+C in a terminal. Often handled alongside SIGTERM in graceful shutdown logic.

exec form, The Dockerfile CMD/ENTRYPOINT syntax using a JSON array. Docker calls execve directly with this array; no shell is involved. The named binary becomes PID 1.

shell form, The Dockerfile syntax without brackets. Docker runs. The shell becomes PID 1; your app is a child process.

tini, A minimal init process designed for containers. It forwards signals to its child process group and reaps zombie processes. Included in Docker and activatable with. Also installable directly in an image.

init process, PID 1 in a process namespace. Its responsibilities include signal forwarding and zombie reaping. In normal Linux systems this is systemd or sysvinit. In containers, it is your app (ideally) or tini.

stop grace period, The time Docker waits between sending SIGTERM and sending SIGKILL. Default 10 seconds. Configurable with, stop grace period in Compose, or STOPSIGNAL in Dockerfile.

STOPSIGNAL, A Dockerfile instruction that overrides which signal Docker sends first (instead of SIGTERM). Useful for apps like nginx that prefer SIGQUIT for graceful shutdown.

zombie process, A process that has exited but whose entry remains in the process table because its parent has not called wait to collect its exit status. Zombies waste PIDs but otherwise consume no resources.

restart policy, A Docker daemon setting (no, always, ) that controls whether and when the daemon automatically restarts a container after its entrypoint process exits.

HEALTHCHECK, A Dockerfile instruction (and Compose key) that defines a probe command Docker runs periodically to determine whether the container is healthy. The result (healthy / unhealthy / starting) is used by orchestrators to route traffic and trigger restarts.

drain, The act of finishing in flight work (completing open HTTP connections, finishing the current database write, flushing a buffer) before exiting. The core activity of graceful shutdown., A Node.js method that stops the HTTP server from accepting new connections and calls callback once all existing connections have ended. The idiomatic way to drain a Node.js server on SIGTERM.

exec (shell builtin), Replaces the current shell process with a new process via execve. Used at the end of wrapper scripts so the application inherits PID 1 rather than being a child of the shell.

Going deeper.

You have now closed the loop on what happens inside a single container at the moment of termination. The natural next question is: who decides when to terminate it?

At the single host scale, you make that call manually. At fleet scale, an orchestrator makes it on your behalf: Kubernetes sends SIGTERM during rolling updates, scale downs, and node drains; AWS ECS does the same during task replacements. The mechanisms are identical, the orchestrator is just another caller of the container lifecycle API, but the timing, concurrency, and consequences operate at a much larger scale.

L10, Registries and the Path to Orchestration closes the curriculum by showing how images travel from your local build to a registry, how digest pinned deployments give you reproducible rollouts, and how every single host concept you have learned, layers, multi stage builds, signals, healthchecks, Compose services, maps directly onto the declarative primitives of orchestration systems like Kubernetes. Understanding graceful shutdown is the prerequisite; L10 shows you the system that will be calling a thousand times a day on your behalf.


Part 14. Registries And Orchestration.

Registries and the Path to Orchestration.
The capstone loop: Push a properly tagged, digest pinned image to a registry, then map every single host concept you have learned onto its orchestrator level counterpart.

Tier: Master Lesson handle: Push a properly tagged image to a registry, reference it by immutable digest, and write a one page architecture note mapping each single host concept you've mastered (image, lifecycle, network, volume, healthcheck) to its orchestrator level counterpart, and where the abstraction changes.

Intuition.

Think about how a music streaming platform distributes tracks. A musician records a master recording in the studio (that's your step, the image). The master is uploaded to a central vault (the registry). Every streaming service, every device, every geography pulls from that vault. Importantly, the vault does not store a track called "latest pop hit" and swap the file out underneath you, it stores content addressed blobs identified by their exact SHA 256 hash. When you pin to a digest, you are pointing at the exact bytes, not a floating pointer that can be silently reassigned.

The tag (v1.4.2, stable, latest) is a convenience label, a post it note stuck to a particular digest. Post it notes can be moved. The digest cannot be changed. Production systems that need reproducibility pin to the digest, use the tag for human readability, and verify that the two agree.

That covers the registry half of this lesson. The orchestration half has a different analogy: a hospital rather than a recording studio. A single nurse on a single shift can handle a patient, that is your on a single host. A hospital, however, guarantees that there will always be a nurse on duty regardless of individual call outs, that medication schedules are respected even if the nurse changes, and that if a ward fills up a patient is routed elsewhere. The hospital does not care which specific nurse fulfills the role; it cares about the desired state ("two nurses on duty at all times, one on pediatrics, one on general"). That desired state, self healing, declarative model is the core mental shift from Docker on one host to a container orchestrator.

Everything you learned in L01, L09 still applies inside an orchestrator. The images are the same. The lifecycle signals from L09 are more important, not less. The healthchecks from L08 become the orchestrator's liveness probes. The networks and volumes from L07 map onto cluster scoped primitives. You are not leaving Docker behind; you are promoting it from a single machine tool to the substrate of a fleet.

What's Actually Happening.

Registries: content addressed blob storage with a metadata layer.

A Docker registry is, at its core, a content addressable blob store wrapped in a REST API that the Docker client and container runtimes know how to speak. When you, the client uploads two kinds of objects:

Layer blobs, each compressed filesystem layer from your image (the ones you spent L03 learning to cache efficiently). Each blob is identified by the SHA 256 hash of its compressed content. If two images share a layer (because they both and ran the same ), only one copy of that blob lives in the registry; both images reference it by digest. This is why a fresh pull of a second image that shares layers with something you already have is so fast, the blobs are either already on disk or already in the registry's deduplicated store.

The image manifest, a JSON document that lists the layer digests in order, records the image configuration (the JSON blob containing CMD, ENV, EXPOSE, labels, and the full build history), and is itself hashed to produce the image digest. This is the string you see as. The manifest is the authoritative description of an image. Change a single byte, even one label, and the digest changes.

A trimmed real manifest looks like this, note that it references layers by digest, not by path:

Hashing this exact document is what produces the image digest, reorder the layers array or edit one field and you get a different entirely.

A tag  is an entry in the registry's tag index that maps a human readable name to a manifest digest. Tags are mutable pointers. Anyone with push access can move to point at a completely different manifest. The digest is immutable by definition; you cannot "re push" to the same digest because the digest is derived from the content.

Image index / manifest list, when you build for multiple architectures (amd64, arm64, arm/v7), you produce one manifest per platform and then produce an index manifest (sometimes called a manifest list) that lists all of them. The single tag points at this index. When the Docker daemon or container runtime pulls that tag, it inspects the index and downloads only the manifest matching its local platform. This is the mechanism behind "build once, run anywhere" multi arch images.

Tagging strategy.

A tag is a communication contract with anyone who will ever run your image. The most common patterns:
Semantic version (v2.1.0), immutable by convention (you never retag an existing semver). Safe to hard code in for a fixed deployment. Easy to audit.
Rolling channel (stable, edge), explicitly a moving pointer. Useful for consumers who always want the latest stable, accept that the content changes.
latest, the default when you push without naming a tag. Universally misused. It means nothing about recency; it simply means "the last push that did not specify a tag". In CI pipelines and production deployments, latest is how you accidentally run last Tuesday's image on a node that didn't repull.
Build metadata, tagging with the Git commit SHA or a timestamp embedded in the tag string gives you traceability without pinning to a digest yourself. Many CI systems do this automatically.

The practical production rule: tag with a version or commit SHA for traceability; additionally record the digest at push time and use it as the authoritative reference in your deployment manifests. The tag tells humans what was deployed; the digest tells the runtime exactly which bytes to run.

Pulling by digest.

This bypasses the tag index entirely and fetches the exact manifest identified by that hash. It will fail if the registry does not contain that digest. It will never silently give you a different image than the one you tested.

In a Kubernetes manifest you would write:

The tag is for humans, the digest is what the runtime actually uses.

Private registries and authentication.

Docker Hub is the default public registry, but you will almost always run a private registry for production workloads. The main options are:
Managed cloud registries, AWS ECR, Google Artifact Registry, Azure ACR. Authentication is delegated to the cloud provider's IAM system; you typically exchange a short lived token for a credential. Check each provider's current docs for the exact auth flow.
Self hosted registries, The reference implementation is the open source registry image (also called Distribution). Suitable for air gapped environments or when you need tight control. Needs TLS and auth configured carefully.
GitHub Container Registry (ghcr.io), integrated into GitHub Actions; images are attached to a repository and inherit its access controls.

Authentication is stored per registry in (or a credential helper that keeps secrets out of that file in plaintext). In CI and in Kubernetes, you provide credentials as a Secret that the runtime mounts at pull time, the secret is never baked into the image itself (that was a lesson from L06).

Image signing and provenance.

Once an image is in a registry you face a new problem: how do you know the image was produced by your CI pipeline and not tampered with in transit or by a supply chain attack? Two mechanisms address this:
Cosign (Sigstore), signs image digests using a cryptographic key or a keyless OIDC backed identity. The signature is stored in the same registry as the image (as an additional artifact attached to the digest). Admission controllers in Kubernetes can verify signatures before allowing a pod to start.
SLSA provenance attestations, supply chain metadata (who built the image, from what source commit, on which build system) attached to the digest. SLSA levels define how much of this provenance is verified and unforgeable.

Both are maturing rapidly; verify the current state of each project's docs before adopting. The conceptual point is: an immutable digest proves what the bytes are; a signature proves who produced them.

The conceptual leap to orchestration.

A single host Docker setup answers: "run this container on this machine." An orchestrator answers: "ensure that at any moment, across my entire fleet, the desired state of my workloads is satisfied."

The desired state model has several consequences:

Declarative over imperative. You do not say "start three copies of myapp on hosts A, B, and C." You say "there should always be three replicas of myapp." The orchestrator figures out the placement, starts replacements when a host fails, and drains a host gracefully before maintenance.

Scheduler. The component that decides which node runs which workload, based on resource requests, constraints, affinity rules, and current utilization. There is no equivalent in single host Docker; placement is implicit (the one machine you're on).

Service abstraction. In Compose (L08), a service name becomes a DNS name on a bridge network. In an orchestrator, a Service (Kubernetes: Service, Swarm: service) is a stable virtual IP and DNS name that load balances across however many replicas are currently healthy. Replicas can be rescheduled to different nodes; the Service address stays constant. The concept is the same as what you learned in L07 and L08, but the implementation spans physical machines.

Rolling updates. To update an image in single host Docker you stop the container and start a new one, there is a window of downtime. An orchestrator can perform a rolling update: start new replicas with the new image, wait until they are healthy (using the healthcheck you authored in L08), then terminate the old replicas. Zero downtime deploys fall out of the model naturally.

Self healing. If a container exits unexpectedly on a single host, in Compose brings it back on the same host. In an orchestrator, if a node disappears, the workloads it hosted are rescheduled across the remaining nodes. The healthcheck (L08) also feeds a liveness probe: if a container is running but not responding, the orchestrator kills and replaces it.

Config and secrets management. Kubernetes Secrets and ConfigMaps, and Docker Swarm secrets, replace the env file and bind mount patterns you learned in earlier lessons. The secret is injected at runtime from a cluster level store, never baked into the image.

Where Compose ends and Kubernetes begins.

Compose is excellent for:
Local development environments
Single host deploys where you own and manage the one machine
Integration test suites in CI (spin up a database, run tests, tear down)
Situations where simplicity and low ops overhead matter more than resilience

Compose is not designed for:
Multi host scheduling
Automatic rescheduling after node failure
Fine grained RBAC over workloads
Horizontal pod autoscaling driven by metrics
Progressive delivery (canary, blue/green) at the platform level

Kubernetes (and to a lesser extent Docker Swarm, Nomad, and others) picks up where Compose leaves off. The Kubernetes learning curve is steep because it solves genuinely harder problems. Every concept you have mastered in this guide is a prerequisite, Kubernetes assumes you already know what an image, a layer, a network, a volume, a healthcheck, and a graceful shutdown signal actually are.

The Workflow (copy this).

This walkthrough uses Docker Hub as the registry. Substitute your registry hostname wherever you see docker.io or yourusername.

Step 1, Log in to your registry.

Docker stores the credential in. If your system has a credential helper configured, the actual secret lives in the system keychain instead of that file in plaintext, prefer that.

Step 2, Build and tag with a version.

You produce two tags pointing at the same image digest. The v1.0.0 tag is your stable reference; latest is a convenience alias you can update on each release.

Step 3, Inspect the local image digest.

Before push this will be empty, the registry digest only exists after the image lands on the registry. Note the local image ID for comparison.

Step 4, Push both tags.

Docker's output will show each layer blob being pushed (or skipped as if a prior push shared those layers). At the end it prints the manifest digest:

Record this digest. This is the authoritative reference for this exact image.

Step 5, Confirm the digest.

You can also confirm via the registry API or your registry's web UI.

Step 6, Pull by digest on another machine (or after clearing local cache).

Step 7, Build a multi arch image (optional but recommended).

You need with a builder that supports multi platform builds. The default builder does not; create one:

Then build and push in one step:

The flag is required because multi arch builds produce a manifest list that can only be stored on a registry, not in the local image store. After this push, any on any supported platform will automatically receive the correct architecture variant.

Step 8, Write your architecture mapping note (see next section).

Produce the Artifact.

Part A, The properly tagged push (commands above produce this).

After completing the workflow you should have:
An image tagged on the registry.
A recorded digest.
A Compose or deployment file referencing the image by both tag and digest:

Part B, The architecture mapping note.

Write this as a one page reference. Below is a template with the answers filled in:

Docker Single Host to Orchestrator: Concept Map

Pitfalls.

Pitfall 1, Relying on latest in production.

latest is a mutable tag. A new push from anyone with registry write access silently changes what gets pulled the next time. Two nodes in your fleet can end up running different images if one node cached latest from last week.

Fix: Always tag with a version or Git commit SHA. Record the digest at push time. Reference images by in deployment configs. Treat latest as a development only alias.

Pitfall 2, Pushing without noting the digest.

The registry reports the digest in the push output. If you close the terminal without recording it, you can recover it with or via the registry API, but it becomes an extra step you forget under pressure.

Fix: In CI, capture the digest from the push output and write it to a build artifact or annotation. Many CI systems (GitHub Actions, GitLab CI) have built in actions that do this automatically, prefer those over manual parsing.

Pitfall 3, Building multi arch images with the default builder.

silently succeeds but produces nothing in your local image store when using the default builder context, or it errors with "no such platform."

Fix: Create a dedicated buildx builder  that uses the driver. This builder runs QEMU emulation for foreign architectures inside a container and can produce manifest lists. Verify with that the platforms you need are listed.

Pitfall 4, Storing credentials in the image.

A classic mistake: in a Dockerfile, or. Even if you delete the file in a later layer, the credential exists in the earlier layer's blob and is readable by anyone who can pull the image.

Fix: This was L06's lesson. At the registry level, the additional protection is: make your registry private, enable registry scanning (Snyk, Trivy, Grype, or your cloud provider's built in scanner), and ensure your CI fails the build if secrets are detected. The scanner is a safety net, not a substitute for not putting secrets in images.

Pitfall 5, Ignoring image scan results.

Pushing to a registry and never looking at scan results is like shipping without running tests. Vulnerabilities in base images are discovered continuously; an image that was clean on push day may be flagged six weeks later.

Fix: Integrate scanning into your CI pipeline as a blocking step on push. Re scan periodically even without a code change, set up registry side scanning with alerting, or run a cron job that rescans and opens tickets. Pinning your base image by digest (L06) makes it easy to know exactly what you're scanning.

Pitfall 6, Treating as a Kubernetes migration path.

Compose and Kubernetes share the declarative philosophy but are not directly translatable. Tools like Kompose can convert a Compose file to Kubernetes manifests, but the output is a starting point, not a finished production configuration. Volume semantics, network semantics, and probe configuration all need to be rethought for the cluster context.

Fix: Use Compose as the local development environment and write separate, purpose built Kubernetes manifests (or Helm charts) for production. They describe the same application but make different assumptions about infrastructure. Keeping them separate prevents the temptation to run Compose in production and avoids force fitting Kubernetes idioms onto a Compose file.

Pitfall 7, Forgetting that orchestrators amplify PID 1 and signal problems.

On a single host, a missed SIGTERM is mildly annoying, the daemon times out and SIGKILLs the container, losing a bit of in flight work. In an orchestrator doing a rolling update across dozens of replicas per day, sloppy signal handling means regular request drops on every deploy.

Fix: The lessons from L09 (exec form, tini or dumb init, explicit SIGTERM handler in application code) are non negotiable in an orchestrated environment. Verify graceful shutdown works correctly before promoting an image to production. Add a rolling update test to your staging pipeline that deploys while synthetic load is running and measures error rate.

Pitfall 8, Conflating Kubernetes complexity with orchestration complexity.

Kubernetes has significant operational overhead and a large API surface. This can feel like "orchestration is complicated." In reality, Kubernetes solves genuinely hard distributed systems problems (split brain, scheduling, declarative reconciliation). Managed Kubernetes services (EKS, GKE, AKE) absorb the control plane operations. For smaller workloads, Docker Swarm or Nomad offer much simpler orchestration with a subset of features.

Fix: Choose the tool that matches the scale and operational capacity of your organization. The conceptual model (desired state, scheduler, service discovery, rolling updates) is universal. The specific API you interact with varies.

Terms Used.

Registry, A service that stores and distributes Docker images. Accepts pushes and serves pulls via the OCI Distribution Specification. Docker Hub, AWS ECR, Google Artifact Registry, and self hosted Distribution instances are all registries.

Repository, A named collection of images within a registry, distinguished by tag. is the repository; includes the tag.

Tag, A mutable human readable pointer to a manifest digest within a repository. Reassignable at any time by anyone with push access.

Digest, The SHA 256 hash of an image manifest. Immutable and content addressed: if any byte of the manifest changes, the digest changes. The canonical identity of an exact image version.

Manifest, A JSON document that describes an image: the ordered list of layer digests, the image config digest, and metadata. Hashing this document produces the image digest.

Image index (manifest list), A manifest that references other manifests, one per supported platform (architecture/OS combination). Enables a single tag to serve multiple architectures.

Multi arch build, A build process that produces an image index covering multiple platforms (e.g., and ). Typically requires and a builder with QEMU support or native cross compile capability.

docker buildx, A Docker CLI plugin that extends with BuildKit features, including multi platform builds, cache export/import, and build attestations.

Content addressable storage, A storage scheme where objects are identified and retrieved by the hash of their content rather than by a name or path. Docker layers and manifests use this scheme.

Pull policy, In orchestrators, the rule governing when the runtime fetches a new copy of an image from the registry (Always, IfNotPresent, Never in Kubernetes). Relevant to how quickly a tag update propagates to running pods.

Cosign / Sigstore, An open source toolchain for signing and verifying container images and other supply chain artifacts. Signatures are stored in the registry alongside the image.

SLSA (Supply chain Levels for Software Artifacts), A framework defining levels of supply chain integrity for software builds. Provides provenance metadata about how and where an artifact was built.

Orchestrator, A system that manages the placement, lifecycle, scaling, and networking of containers across a cluster of machines according to a declared desired state. Kubernetes, Docker Swarm, and Nomad are examples.

Desired state, The declarative description of what should be running: "three replicas of myapp:v1.0.0, always." The orchestrator's control loop continuously reconciles actual state with desired state.

Pod, The atomic scheduling unit in Kubernetes: one or more containers that share a network namespace, localhost, and optionally storage volumes. Always scheduled together on the same node.

Deployment, A Kubernetes resource that manages a set of identical pods (a ReplicaSet) and provides declarative updates, rollbacks, and scaling.

Service (Kubernetes), A stable virtual IP and DNS name that load balances traffic across the pods selected by a label selector. Decouples consumers from the ephemeral IPs of individual pods.

PersistentVolumeClaim (PVC), A Kubernetes resource that requests durable storage. Fulfilled by a PersistentVolume backed by a real storage system (cloud disk, NFS, CSI driver).

Liveness probe, A Kubernetes healthcheck that determines whether a container should be restarted. Maps to Docker's HEALTHCHECK with restart behavior.

Readiness probe, A Kubernetes healthcheck that determines whether a container should receive traffic from a Service. A container can be live but not ready (still warming up, draining a connection).

Rolling update, An update strategy that incrementally replaces old replicas with new ones, maintaining availability throughout. Controlled by maxSurge and maxUnavailable in a Kubernetes Deployment.

Admission controller / admission webhook, A Kubernetes extension point that intercepts API requests before they are persisted. Used to enforce policies such as "all images must be signed" or "all images must come from an approved registry."

Helm, The de facto package manager for Kubernetes. Charts are templated collections of Kubernetes manifests parameterized by a values.yaml file.

Going Deeper.

You have now closed the full loop: from the mental model of images and containers (L01), through Dockerfile authoring and layer optimization (L02, L03), build context discipline (L04), multi stage production images (L05), security hardening (L06), persistence and networking (L07), Compose orchestration (L08), graceful lifecycle management (L09), and now registry mechanics and the bridge to fleet scale orchestration.

What to study next:
Kubernetes fundamentals, Start with the official interactive tutorial at kubernetes.io/docs/tutorials/. The concepts you should feel familiar with immediately: Pod, Deployment, Service, Namespace, ConfigMap, Secret. The concepts that will be genuinely new: Ingress, RBAC, resource requests/limits, node affinity, DaemonSet, StatefulSet.
A managed Kubernetes cluster, Standing up kind (Kubernetes in Docker) or k3s locally, or using a managed service trial, lets you apply everything from this guide in a real cluster environment. The moment you do after a bad deploy and watch traffic seamlessly shift back, the desired state model clicks.
GitOps, ArgoCD and Flux implement the principle that your Git repository is the single source of truth for cluster state. A push to the repository triggers a reconciliation loop that brings the cluster into the declared state. This extends the declarative model you learned in Compose to the full cluster lifecycle.
Observability, At scale, becomes, which becomes a log aggregation system (Loki, Elasticsearch). Metrics move to Prometheus + Grafana. Distributed tracing (OpenTelemetry) gives you request flows across services. These are the operational primitives that make running dozens of containers in production survivable.
Supply chain security, Deepen your understanding of Cosign, SLSA provenance, and the in toto framework. Admission controllers like Kyverno or OPA/Gatekeeper let you enforce signing policies cluster wide.

Bridge to the next system: Everything you know about building a correct, minimal, gracefully shutting down container is the table stakes for Kubernetes. The orchestrator does not hide poor container behavior, it amplifies it across a fleet. Master the container first; the cluster will reward you.


Part 15. Debug.

Docker, Containers: Debugging at Staff Level.
The playbook for when a container won't start, won't stay up, or works on your laptop and nowhere else, how to fail mode triage, bisect, corner the classics, and know when to stop root causing and stabilize.

Containers fail in a small number of characteristic ways, and once you can name the family a failure belongs to, you've already halved the search space. This doc is the field manual: the taxonomy, the first fifteen minutes sequence, the bisection moves that are specific to how containers are built and run, and the judgment call of when to mitigate instead of investigate. It leans on the tools for the how and the concepts ladder for the why.

How this layer fails.

Docker failures cluster into families. Recognizing the family is most of the diagnosis:
Build time failures. The image never assembles. Sub families: a cache invalidation surprise (a layer rebuilds and re runs a step that now fails against a moved upstream); a build context problem (a COPY can't find a file because paths resolve relative to the context root, not your shell, or the file was excluded by ); a network dependent RUN (an apt/npm step that fails because a package index moved); or a multi stage referencing an artifact the earlier stage didn't actually produce.
Start time crashes. The image is fine but the container dies immediately. Exit (entrypoint not found, often a shell form/exec form path issue or a missing binary in a minimal base), (found but not executable), or (the app itself errored on boot, a missing env var, an unreachable dependency at startup). The tell is a container that appears in but never in.
Runtime kills. The container ran, then the daemon or kernel ended it. Exit is the signature, a SIGKILL, almost always an OOM kill (exceeded its memory limit) or a that overran the grace period because the app ignored SIGTERM. Exit is a clean SIGTERM shutdown. This family is the L09 territory: PID 1, signals, and graceful shutdown.
The container lies about being healthy. The process is up (so says "running") but the app is wedged, deadlocked, or not accepting connections. Without a healthcheck, Docker cannot tell the difference and neither can you at a glance.
Persistence and permission faults. Data that should survive a recreate vanishes (it was in the ephemeral writable layer, not a volume), or the process can't write to a mounted volume because the directory is root owned and the app runs as non root, the L07 ownership trap.
Networking faults. Container A can't reach container B by name (they're on the default bridge with no DNS, not a user defined network), or a port "isn't exposed" (someone used EXPOSE, which is documentation, and forgot to actually publish). Or the app binds to inside the container, making it unreachable from outside no matter how you publish the port.
Environment divergence failures, "works on my machine." The image runs on your laptop and fails in CI or prod: a different host CPU architecture (an arm64 image on an amd64 host or vice versa), a latest tag that moved, a missing env var that happened to exist in your shell, or a file that existed locally but was d out of the image.

The triage sequence.

The first fifteen minutes have an order, and the order exists because each step either resolves the incident cheaply or tells you which instrument to reach for next. Do them in sequence; jumping ahead wastes the cheap signal.

1. and read the exit code, first, always. This is the cheapest, highest information move. The status column frequently names the whole problem: sends you toward memory/kills, toward a broken entrypoint, toward app logs, toward "your CMD ran to completion when you expected a server," Restarting toward a crash loop. You look here first because the exit code routes everything after it.

2. for the process's own account. With the exit code as context, read what the app said. A with a stack trace ending in "connection refused to db" is solved. The caveat that saves you: if the logs are empty, that's data, either the output was buffered and lost on a hard exit (fix the buffering and re run), or the daemon killed the process before it logged anything (a kill, not an app error, go to step 4).

3. when config reality is in question. If the logs suggest a misconfiguration, wrong env, wrong mount, an entrypoint you didn't set, stop guessing and read ground truth. The state subtree carries the exit code, the OOM killed boolean, and the finish timestamp in one place. An OOM flag of true ends the investigation here: it's a limit problem, not a logic bug.

4. / when the kill is unexplained. If steps 1, 3 say "killed" but not "why," events names the actor (kernel OOM vs. operator stop vs. failed health restart) with a timestamp, and stats (or your pre existing metrics) shows the resource curve. This is where "it just dies" becomes "it OOMs 40 seconds into a traffic spike."

5. in, only once you know it stays up long enough to board. For "up but wrong" failures, board the running container and investigate from inside its namespace: config file locations, real volume permissions, and DNS/connectivity to dependencies tested from within the container. For crash on boot you can't exec (nothing to board), instead override the entrypoint to launch a shell instead of the failing command, then inspect the environment the app would have seen.

The logic of the order: cheap and broad before expensive and narrow. The exit code is one glance and routes everything; logs are the app's confession; inspect is ground truth; events/stats explain kills; exec is the deepest and most expensive, so it's last.

Localizing the fault.

The core question in any bisection is "how do I cut the search space in half?" Containers give you unusually clean cut planes because the build is layered and the runtime is composable.
Bisect the Dockerfile with and stage boundaries. A multi stage build hands you natural cut points. When something's wrong with the produced image, build and run an earlier stage with and check whether the fault is already present. Present in the builder stage but not before it? The problem is in the build steps. Absent until the final stage? It's the or the runtime base. You've halved the Dockerfile with one flag.
Bisect the layers with. For "why is this image huge" or "where did this file come from," history maps size and provenance to specific layers. The fat layer or the layer that introduced a stray file is your search target, you don't grep the whole image, you open the one layer history fingered.
Bisect build vs. runtime. A huge amount of confusion dissolves once you decide whether the fault is at build time or run time. If the image builds clean but the container misbehaves, stop reading the Dockerfile, the problem is runtime config, env, mounts, or networking. If the build fails, runtime config is irrelevant. The L02 build time vs run time distinction is a bisection tool, not just a concept.
Bisect the cache. When a build behaves differently than expected, is a bisection instrument: if a clean build succeeds where a cached one failed, the fault is a stale cache artifact, not your current Dockerfile. If both fail identically, the cache is innocent and the problem is real.
Bisect the network by namespace. For connectivity failures, the cut plane is "does it work from inside the container's namespace vs. from the host?" Test resolution and reachability with exec inside the container. Works from host but not container becomes a container network problem (wrong network, no DNS). Fails from both becomes the dependency itself is down. Never diagnose container networking from the host shell; you're testing the wrong namespace.
Bisect the environment by shrinking the delta. For "works here, not there," enumerate what differs, CPU architecture, base image digest, env vars, published ports, mounted paths, and eliminate one difference at a time until the behavior flips. The flip identifies the culprit.

The hard bugs.

The classics, the ones that eat afternoons, and how a staff engineer corners each.

The instant death container with empty logs. It's in as exited, logs shows nothing, and you're blind. The trap is concluding "the app is silent." Usually the output was buffered and evaporated on the hard exit, or the entrypoint failed before the app ever ran. Corner it two ways: force unbuffered output and re run so the dying breath flushes; and if that's still empty, override the entrypoint with a shell and run the app's start command manually from inside, now you see the error the container swallowed, live, before it kills the process.

The SIGTERM ignoring zombie (the ungraceful shutdown). seems to "hang" for the full grace period, then the container dies with and in flight work is lost. The root cause is L09: the app is running as a child of a shell (shell form CMD) that doesn't forward SIGTERM, or the app is PID 1 but doesn't handle SIGTERM. Corner it by confirming the process tree inside the container, is your app actually PID 1, or is a shell? Switch to exec form CMD so signals reach the process directly, add explicit SIGTERM handling to drain and exit, and use an init (/tini) if you also need zombie reaping. The tell is that stop always takes exactly the grace period, a process that handled SIGTERM would exit sooner.

The intermittent OOM under load. Runs fine for hours, then dies during a traffic spike, and by the time you look there's nothing to see because stats died with the container. This is a heisenbug of the worst kind, the evidence self destructs. Corner it with pre positioned observability: stream filtered to the container before reproducing, so you catch the OOM event the instant it fires; and rely on pre existing time series metrics (not stats, which is gone) to see the memory climb. Confirm via the OOM killed flag in inspect. The fix is a limit adjustment or a genuine leak hunt inside the app, but first you must catch it, which means the instrumentation had to exist before the incident.

The vanishing data / permission denied volume. Data disappears on recreate, or the app can't write to its mount. Two distinct root causes that look similar. Vanishing data means it was written to the ephemeral writable layer, not a volume, corner it by confirming the write path is actually inside a named volume or bind mount, not just any directory. Permission denied means the L07 non root trap: the volume directory is root owned and your non root USER can't write. Corner it by exec ing in and checking the actual ownership and permissions of the mount point against the UID the process runs as; the fix is a chown in the entrypoint or aligning the UID.

The cache poisoned build ("it built last week"). A build that used to work now produces a broken image, or two developers get different images from the same Dockerfile. The culprit is usually a mutable input the cache trusted, a latest base tag that moved, or a / whose upstream changed while the layer stayed "cached." Corner it with to prove the cache is the variable, then eliminate the mutability: pin the base image by digest and pin dependency versions so the build is reproducible across time and machines (L06). The signature is non determinism, same source, different image, which always points at an unpinned input.

False trails.

Symptoms in this domain that reliably send people at the wrong cause:
" is empty, so the app never started." Frequently false. The app may have started, logged to a file inside the container (invisible to ), or died with buffered output unflushed. Empty logs are a clue about plumbing, not proof of no execution.
"EXPOSE is there, so the port is published." No. EXPOSE is documentation only; publishing requires at run time (L07). People stare at the Dockerfile when the fix is a run flag.
"It resolves on my host, so container networking is fine." The host and the container are in different network namespaces. Host side DNS and reachability say nothing about what the container sees. Always test from inside the container.
"Exit, so the app crashed." is a kill from outside, not an app crash, the process was terminated by SIGKILL, overwhelmingly an OOM kill or a forced stop. Chasing app logic for a wastes hours; the answer is in inspect's OOM flag and events.
"The container says running, so the app is healthy." running means the process exists, not that the app works. A wedged, deadlocked, or not yet ready app reports running right up until users complain. Only a real healthcheck closes this gap.
"The image is huge because the app is big." Usually it's an uncleaned package cache, a leaked build context, or dev dependencies that a multi stage build should have left behind, history almost always fingers infrastructure bloat, not application code (L05, L06).
"It's slow to build because the build is complex." Often it's a busted cache: a COPY catching a churning file invalidates every layer after it, forcing a full rebuild each time. The fix is instruction ordering and, not a faster machine (L03).

When to stop debugging.

Root causing and stabilizing are different jobs, and a staff engineer knows which one the moment demands. The rule of thumb: if users are being harmed right now and you have a known good previous state, you stabilize first and investigate second. Curiosity is not an incident strategy.

Concretely, stop root causing and mitigate when:
A known good image exists and the current one is broken. Roll back to the previous digest (not latest, which may have moved, this is exactly why L10 argues for pinning production by immutable digest). A digest rollback is deterministic and fast; a live root cause is neither.
The failure is a resource kill you can bound. If it's an OOM crash loop, raising the memory limit or scaling out stops the bleeding while you hunt the leak on your own schedule. You don't need the root cause to stop the pager.
A restart policy or healthcheck can hold the line. A well configured restart policy plus a real healthcheck can keep a flapping service serving while you diagnose, provided the restarts aren't themselves harmful (a crash loop that corrupts data must be stopped, not restarted).

Preserving evidence while you stabilize is the part amateurs skip and then regret. Before you rm the broken container or roll it away:
Capture to a file, the writable layer and its logs may be gone after removal.
Capture output, it holds the exit code, OOM flag, and resolved config that explain the death, and it's gone once the container is.
Note the exact broken image digest so you can reproduce and investigate it in a non production environment later.
If the writable layer's state matters, (or copy files out) before removal, otherwise the runtime changes evaporate.

Then roll back, confirm the mitigation held, and do the root cause on a copy, on your own time, with the pressure off. The discipline is: mitigate the harm, preserve the evidence, investigate the corpse in the morgue, not on the operating table.

See also.
Tools, the instrument panel these moves drive.
Concepts ladder, the runtime mental models the failures violate.
Debugging, the general systematic debugging discipline underneath.
Incident response, the mitigate first, preserve evidence practice at team scale.
Kubernetes, where these single host failure modes reappear as pod crash loops, OOMKilled, and probe failures.


Part 16. Tools.

Docker, Containers: Tools.
The staff engineer's instrument panel for images, containers, and the runtime, what each tool actually tells you, and what it quietly cannot.

Most Docker tutorials teach run, build, ps, logs and stop. That is the cockpit's ignition switch, not its instrument panel. The difference between someone who "uses Docker" and someone who diagnoses a container that dies three seconds after start is which readouts they trust, in what order they consult them, and what they set up before the incident. This doc is the panel. It assumes you already have the concepts ladder, images vs. containers, layers and the cache, the build context, PID 1, digests, under your belt, and shows how a staff engineer reaches for instruments.

The toolbox at a glance.

Core tools, deeply., the mortuary, not just the ward.

What it is: a listing of containers and their state. The tutorial uses it to confirm something is running. The staff move is the: the containers that matter during an incident are usually the ones that already died, and plain ps deliberately hides them.

How a staff engineer uses it: you read the STATUS column as a diagnosis, not a label. means the process finished cleanly, often a sign your CMD ran to completion when you expected a long lived server (a foreground/background mistake). is the fingerprint of a SIGKILL, 128 + 9, which usually means an OOM kill or a that blew through the grace period because the app ignored SIGTERM (see L09). is a generic app level failure; go read the logs. Restarting in a loop means a restart policy is dutifully resurrecting something that crashes on boot, a crash loop.

Power move: treat the exit code as a decoder ring. becomes killed (OOM or forced stop); becomes clean SIGTERM (128 + 15); becomes segfault (128 + 11); / becomes the entrypoint wasn't executable or wasn't found. You can often skip straight to the right instrument based on that number alone.

Blind spot: it tells you that a container exited and its code, but not why the process chose that code. A doesn't distinguish an OOM kill from an operator forced kill, that distinction lives in and inspect, not here., the app's own account.

What it is: whatever the container's PID 1 wrote to stdout/stderr, which is where Docker's logging captures output. Tutorials tail it. Staff engineers know its sharp edges.

How a staff engineer uses it: follow live with, but pair it with so you can correlate a log line against a entry or an external alert to the second, otherwise you are guessing at ordering. Use to grab only the last N lines from a chatty long running service instead of drowning in history. The crucial mental model: logs only shows what the process wrote to stdout/stderr. If your app logs to a file inside the container, shows nothing and you will falsely conclude the app is silent, that is a configuration smell, not a Docker bug.

Power move: when a container dies instantly and there's "nothing in the logs," the output was often buffered and lost on a hard exit. Set your runtime to unbuffered/line buffered output (for example, Python's unbuffered mode) so the last words before death actually reach the log. The dying breath is usually the whole diagnosis.

Blind spot: it cannot show you output the process never flushed, output written to a file, or anything the daemon did (kills, OOM, health state changes). For those, you need events., ground truth for configuration.

What it is: the full resolved JSON for a container or image, the actual mounts, environment, network attachments, entrypoint/cmd, restart policy, health status, and the exit reason including whether it was OOM killed.

How a staff engineer uses it: this is the tool for "but I configured it that way." Your mental model of the container and its real config diverge constantly, a stale env var, a bind mount pointing at the wrong host path, an entrypoint from the base image overriding your CMD. inspect is the arbiter. Rather than scrolling a wall of JSON, use the flag with a Go template expression to pull exactly the field you want (the OOM killed boolean, the mount list, the resolved env). Learn to extract the state subtree first, it carries the exit code, the OOM flag, and the finished at timestamp in one place.

Power move: on a container that keeps getting killed, inspect the state and read the OOM killed flag directly. If it's true, you have your answer in one command and can stop hunting through logs, the kernel killed it for exceeding its memory limit, and your fix is a limit change or a leak hunt, not an app logic bug.

Blind spot: inspect is a snapshot of declared and current state, not a time series. It tells you the memory limit and whether the last death was an OOM, but not the memory trajectory that got you there. For the climb toward the ceiling you need stats., the live resource gauge.

What it is: a streaming, top like view of per container CPU, memory (used vs. limit), network, and block I/O.

How a staff engineer uses it: you watch the memory column relative to the limit column, not in absolute terms. A container sitting at 480MB is meaningless until you see the limit is 512MB, now you know an OOM kill is minutes away. For CPU, sustained pegging near the container's allotment means throttling, which manifests to users as latency, not errors, so it's easy to misattribute. Run it during a load test, not just during an incident, so you know the normal shape.

Power move: leave stats streaming in a side terminal while you reproduce a suspected memory leak. Watching the number climb monotonically and never recede, versus sawtoothing as GC runs, is the difference between "a leak" and "normal churn," and you see it in real time instead of inferring it from a corpse.

Blind spot: it's current only and disappears when the container dies. It cannot reconstruct the resource curve of a container that already OOM'd, for retrospective analysis you need real metrics instrumentation you set up ahead of time (see "Setup that pays rent")., boarding the moving ship.

What it is: run a new process inside an already running container, most usefully an interactive shell.

How a staff engineer uses it: this is your teleporter into the container's actual runtime reality, its filesystem as merged by the union mount, its network namespace, its environment. You use it to answer questions the outside can't: is the config file actually where the app expects it? Can this container resolve and reach its database by service name? What are the real file permissions on that mounted volume (the classic non root ownership trap from L07)? You test DNS and connectivity from inside the namespace, because a name that resolves on your host means nothing about what resolves in the container's network.

Power move: when a minimal or distroless image has no shell to exec into (a deliberate security choice from L06), you're not stuck, you can attach debugging tooling into the running container's namespaces via the ephemeral debug container capability rather than rebuilding the image with a shell baked in. Reach for that instead of polluting a hardened production image.

Blind spot: exec shows you the container now, after it started successfully. It's useless for a container that crashes before it's up, there's nothing to board. For crash on boot, you override the entrypoint to drop into a shell instead of the failing command, then investigate from the inside before the crash ever happens.

/ buildx, the assembly line, made visible.

What it is: the image builder. Modern builds run through BuildKit, whose default output is condensed. The staff move is making it verbose.

How a staff engineer uses it: when a build is mysteriously slow or a cache layer you expected to hit keeps rebuilding, switch to plain progress output  to see the full log of every step and whether each was pulled from cache. This is how you confirm the L03 ordering discipline actually worked, that a source only edit reused the dependency install layer instead of busting it. When you need to prove a build failure isn't a stale cache artifact, force a clean build with. When you want a test or debug image out of a multi stage file, build a named stage with (from L05).

Power move: read the "CACHED" markers in plain output as a diagnostic of your Dockerfile's structure. If a layer you never touched is rebuilding, some earlier instruction is silently invalidating it, usually a COPY that's pulling in a file that changes every build (a timestamp, a lockfile churn, a ref). The cache boundary tells you exactly where to look.

Blind spot: the build log tells you what built, not what's in the final image or how big each contribution is. For that you switch tools to history., the image's autobiography.

What it is: a layer by layer breakdown of an image showing the instruction that created each layer and its size contribution.

How a staff engineer uses it: this is the image bloat and secret leak instrument. When an image is 900MB and should be 90, history (with the no truncate flag so long commands are fully visible) shows you which layer added the weight, a forgotten build cache, a package manager's index left uncleaned, a COPY of the whole context. It's also how you confirm the L06 lesson that a secret deleted in a later layer still lives in the earlier layer where it was added, history reveals the layer that introduced it, because deleting a file in a subsequent layer doesn't remove it from the layer that added it.

Power move: pair history with a layer exploration tool to actually open the fat layer and see its contents. The size number tells you which layer; opening it tells you what, which is the difference between "the image is big" and "we're shipping 400MB of apt cache."

Blind spot: it describes the image at rest. It says nothing about runtime behavior, and for intermediate multi stage layers that were left behind, it only shows what made it into the final image, the stages you discarded are invisible here by design., the daemon's flight recorder.

What it is: a real time stream of everything the daemon does, container create/start/die/kill/oom, health status transitions, network connects, image pulls.

How a staff engineer uses it: this is the tool that answers "who killed my container." When a container vanishes and the logs are ambiguous, events distinguishes an OOM event from an operator stop from a failed healthcheck triggering a restart, each is a distinct event type with a timestamp. During a flapping restart incident, streaming events shows you the exact die becomes start becomes die cadence and whether a health transition is the trigger.

Power move: start streaming events before you reproduce an intermittent kill, filtering to the container or event types you care about. Because it's timestamped and live, you catch the causal event the instant it happens instead of reconstructing it from corpses, this is how you catch an OOM that only fires under a specific traffic pattern.

Blind spot: it reports daemon level actions, not application internals. It'll tell you the container was OOM killed but not which allocation pushed it over, that's an app profiling question, not a Docker one.

Choosing under pressure.

The instrument you reach for first depends on the shape of the failure. The common situations:

"The container won't stay up (crash loop)." Start at and read the exit code, it often names the cause outright ( OOM/kill, bad entrypoint, app error). Then for the app's dying words (make sure output is unbuffered or you'll see nothing). If the logs are empty and the exit is, jump to for the OOM flag and /events to confirm memory. Do not start by editing the Dockerfile, diagnose before you change.

"It's up but broken (wrong behavior, can't reach a dependency)." Board it with and investigate from inside the actual namespace: check config file locations, env vars, and, critically, test DNS and connectivity to the dependency from within the container, because host side resolution proves nothing about the container's network view. If connectivity fails, to confirm both containers share a user defined network with working name resolution (L07).

"The build is slow or failing." Go straight to build output and read the CACHED markers. A rebuild of an untouched layer means an upstream instruction is invalidating the cache, usually a COPY catching a churning file, fixable with and instruction reordering (L03, L04). For a hard build error, confirm it's real with before spending time on it.

"A whole multi service stack is misbehaving." Use for the interleaved cross service view, the fault usually lives in the seam between services (a dependency that started before it was ready, because depends on gates start order, not readiness, L08). shows you which service is unhealthy or restarting so you know which single container instrument to aim next.

Setup that pays rent.

The staff move is that the incident is not the time to add observability. You instrument before you need it, because the tools above have a shared blind spot: most of them only show you the present, and a dead container has no present. What you configure ahead of time:
Healthchecks on every long lived service. A healthcheck turns "the container is running" (a lie, the process is up but the app is wedged) into "the container is healthy" (the truth). It also feeds restart policies and Compose's readiness gating. Without it, reports a hung app as perfectly fine. Define one that actually exercises the app's readiness path, not a trivially always passing check.
Unbuffered, structured stdout/stderr logging, never log to a file inside the container. The entire pipeline depends on the app writing to stdout/stderr, and the last line before a crash is usually the diagnosis. Configure unbuffered output so that dying breath actually flushes, and log structured (JSON) lines so they're greppable and correlatable by timestamp. A container that logs to an internal file is a container you've blinded yourself to.
Explicit memory (and CPU) limits, plus real metrics collection. Set limits so the failure mode is a clean, attributable OOM kill the kernel records, an unlimited container that eats the host takes everything down with it and leaves you nothing to inspect. Then wire real metrics (a monitoring agent scraping container stats over time) because evaporates when the container dies; only pre existing time series data lets you see the memory curve that led to a 3am OOM.
Pinned base images by digest, and a vulnerability scan in CI. Pinning by immutable digest (not a mutable tag) means "it worked yesterday" is reproducible today, you've removed an entire class of "nothing changed but it broke" mysteries where a latest tag silently moved underneath you (L06, L10). Running a scanner (, trivy, or grype, check current docs for exact invocation) in the pipeline means you triage CVEs on your schedule, not during a breach.
A from day one. It's cheap insurance against two expensive failures: a bloated build context that slows every build, and a secret (, a key file) accidentally tarred up and baked into an image where it persists in a layer forever (L04).

Configure these while the system is calm. Every one of them converts a future 3am guessing game into a single readout you can trust.

See also.
Debugging at staff level, how to drive these instruments during an actual incident.
Concepts ladder, the mental models these tools observe.
Kubernetes, where these single host instruments get orchestrator level counterparts.
Debugging, the general discipline underneath the domain specific moves here.
SRE & reliability engineering, healthchecks, limits, and metrics as a reliability practice.


Part 17. Dictionary.

Docker, Containers: Dictionary.
Exhaustive alphabetical glossary of Docker and container ecosystem terms.
Entries are plain language definitions (1, 3 sentences) with brief examples where helpful.
Verify version specific limits and pricing against current official docs.

A.

ADD
A Dockerfile instruction similar to COPY but with extra powers: it can fetch remote URLs and automatically decompress archives into the destination path. Because its implicit behavior makes builds less predictable, the convention is to prefer COPY for local files and (or similar) for remote fetches, reserving ADD only when auto extraction is genuinely needed.

Alpine
A minimal Linux distribution ( 5 MB base image) built on musl libc and BusyBox, commonly used as a base image to produce small, fast to pull container images. Its small attack surface also reduces the number of vulnerabilities a scanner can find, though incompatibilities with glibc linked binaries occasionally cause surprises.

Attach
The command connects your terminal's stdin/stdout/stderr to a running container's PID 1 process. Unlike, attaching to PID 1 means pressing Ctrl+C sends a signal to the main process and may stop the container.

B.

Base image
The starting point declared in the first FROM instruction of a Dockerfile; every subsequent layer is built on top of it. Choosing a minimal, well maintained base image (e.g., alpine, distroless, or an official slim variant) reduces image size and vulnerability exposure. The special base is an empty filesystem used to build truly minimal images.

Bind mount
A host filesystem path mounted directly into a container at runtime, so changes on either side are immediately visible to the other. Bind mounts are ideal for development workflows (live code reloading) but couple the container tightly to the host directory layout, making them less portable than named volumes.

Bridge network
The default virtual network driver Docker uses when you run a container without specifying a network. All containers on the same bridge can communicate with each other by IP, and the bridge connects to the host network via NAT. User defined bridge networks (created with ) are preferred over the default bridge because they provide automatic DNS based service discovery.

Build argument (ARG)
A build time variable declared with the ARG instruction in a Dockerfile and passed in via on the command. Unlike ENV, ARG values do not persist into the running container; however, they still appear in the image's build history, so they should not carry secrets.

Build cache
Docker's mechanism for reusing previously built layers when a Dockerfile is rebuilt. Each instruction is compared against the cache using the instruction text and, for COPY/ADD, the file checksums; if nothing changed, Docker reuses the cached layer instead of re executing. Ordering instructions from least to most frequently changing (e.g., installing dependencies before copying source code) maximizes cache hits.

Build context
The set of files and directories sent to the Docker daemon when you run. By default it is the directory you specify, but only the files not excluded by are transmitted. A large, unfiltered build context bloats every build; keeping it tight speeds up transfers and avoids accidental secret inclusion.

Build target
A named intermediate stage in a multi stage Dockerfile, referenced with to stop the build at that stage. Useful for producing a dedicated test image or a debug image without shipping that stage's tools into the final production image.

C.

CMD
The Dockerfile instruction that specifies the default command (and arguments) to run when a container starts, if no command is given on the CLI. There can only be one effective CMD per Dockerfile (the last one wins). When used alongside ENTRYPOINT, CMD provides the default arguments that can be overridden at runtime.

Container
A running (or stopped) instance of an image, a lightweight, isolated process that uses Linux namespaces and cgroups to appear as its own environment. Containers share the host kernel but have their own filesystem, network stack, and process tree. Unlike a virtual machine, a container does not boot a separate OS kernel.

Container lifecycle
The sequence of states a container passes through: created becomes running becomes paused becomes stopped (exited) becomes removed. Understanding the lifecycle matters for restart policies, health checks, and cleanup scripts.

Container registry
See Registry.

COPY
The Dockerfile instruction that copies files or directories from the build context (or from a previous build stage via ) into the image filesystem. It is preferred over ADD for straightforward local file copies because its behavior is explicit and predictable.

COPY from
A flag on the COPY instruction that sources files from a named or numbered stage within the same multi stage Dockerfile (or from an external image). This is the primary mechanism for extracting only the compiled artifacts from a build stage and leaving compilers and dependencies behind. Example.

D.

Daemon
The long running background service (dockerd) that manages images, containers, networks, and volumes on a host. The Docker CLI communicates with the daemon over a Unix socket (or TCP). Rootless mode allows the daemon to run without root privileges, reducing the risk of container escapes.

Desired state
An orchestration concept describing the configuration you declare (e.g., "3 replicas of service X running image Y"). The orchestrator continuously reconciles actual state with desired state, restarting crashed containers or rescheduling them to healthy nodes.

Digest
A content addressable SHA 256 hash of an image manifest, providing an immutable reference regardless of tag reassignment. Pinning to a digest  guarantees you always pull the exact same bytes; a tag alone offers no such guarantee because it can be moved.

Distroless
A class of base images (popularized by Google) that contain only the language runtime and application dependencies, no shell, package manager, or other OS utilities. This drastically reduces the attack surface but makes interactive debugging inside the container impossible, so distroless images are best paired with a separate debug variant.

Docker Compose
See docker compose.

docker compose
A tool (and YAML file format) for defining and running multi container applications on a single host. Each service, network, and volume is declared in, and a single command starts the whole stack. Compose is primarily a development and testing tool; production workloads typically graduate to an orchestrator such as Kubernetes or Docker Swarm.

Dockerfile
A plain text script of instructions that tells Docker how to build an image step by step. Each instruction (FROM, RUN, COPY, etc.) produces a new image layer. The Dockerfile is the reproducible specification for an image, analogous to a recipe.

E.

ENTRYPOINT
The Dockerfile instruction that sets the executable that always runs when the container starts. Unlike CMD, it cannot be overridden by passing a command on (only overrides it). The common pattern is ENTRYPOINT as the fixed executable and CMD as its default arguments, so users can pass custom arguments without replacing the binary.

ENV
A Dockerfile instruction that sets environment variables baked into the image, visible to all subsequent build steps and to the running container. ENV values appear in output, so they must not carry sensitive secrets.

Exec form
The JSON array syntax for CMD, ENTRYPOINT, and RUN instructions. Exec form runs the executable directly without a shell, so shell features (variable expansion, pipes) are unavailable but signals are delivered directly to the process rather than through a shell wrapper.

EXPOSE
A Dockerfile instruction that documents which port(s) the container listens on at runtime. It does not actually publish the port to the host, that requires on or in Compose. It serves as metadata for tooling and human readers.

F.

FROM
The first instruction in every Dockerfile (excluding optional ARG declarations before it), which specifies the base image to build upon. A multi stage Dockerfile contains multiple FROM instructions, each starting a new stage. starts from an empty filesystem.

G.

Graceful shutdown
The process by which a container's main process catches SIGTERM, finishes in flight work, and exits cleanly before the stop timeout expires (after which Docker sends SIGKILL). Applications that ignore SIGTERM or that have PID 1 problems will be killed hard, risking data loss or interrupted connections.

H.

Healthcheck
A Dockerfile HEALTHCHECK instruction (or Compose key) that specifies a command Docker runs periodically to determine whether a container is healthy, unhealthy, or starting. Orchestrators use health status to gate traffic routing, trigger restarts, or delay dependent service startup. Example.

Host network
A Docker network mode  where the container shares the host's network namespace directly, bypassing NAT. The container sees (and exposes) ports on the host IP without any port publishing step, at the cost of network isolation.

I.

Image
A read only, layered filesystem snapshot plus metadata (environment variables, default command, exposed ports, etc.) that serves as the template for creating containers. Images are immutable; running one produces a container that adds a thin writable layer on top.

Image scanning
The practice of analyzing an image's filesystem (OS packages, language dependencies) against a database of known CVEs (Common Vulnerabilities and Exposures). Tools such as Trivy, Grype, Snyk, and Docker Scout perform this analysis; integrating scanning into CI prevents vulnerable images from reaching production. See also Vulnerability scan.

Image signing
Cryptographically signing an image manifest so consumers can verify its provenance and integrity. Docker Content Trust (DCT) uses Notary; the newer Sigstore/Cosign ecosystem provides keyless signing tied to OIDC identity. Signing closes the gap between pulling a tagged image and knowing it was built by a trusted source.

Init process
A minimal PID 1 process whose job is to forward signals to child processes and reap zombie processes. In containers, the application often runs as PID 1 inadvertently (via exec form), which is fine if it handles SIGTERM and never forks; otherwise a purpose built init like tini should be used. See also Tini, Zombie reaping.

K.

Kubernetes
An open source container orchestration platform that automates deployment, scaling, and management of containerized workloads across clusters of hosts. Kubernetes operates on the desired state model: you declare what you want (Deployments, Services, etc.) and the control plane reconciles reality to match. It has largely become the industry standard orchestration layer above Docker.

L.

Layer
A single read only filesystem diff produced by one instruction in a Dockerfile (RUN, COPY, ADD). Layers are stacked using a union filesystem to present a unified view. Layers are content addressed and shared across images, so if two images share a base, the shared layers are stored and transferred only once.

M.

Manifest list
A top level OCI/Docker object that maps a single image tag to multiple platform specific image manifests (e.g., ). When you, Docker automatically selects the manifest for your platform. Also called a multi architecture image or fat manifest.

Multi architecture image
An image published with a manifest list so that a single tag works on multiple CPU architectures and operating systems. Builders use with to produce and push platform specific layers, then merge them into one manifest list. See also Manifest list.

Multi stage build
A Dockerfile pattern using multiple FROM instructions to separate build time concerns from runtime concerns. An early stage installs compilers and builds the application; a later stage copies only the compiled artifacts into a clean base image. The result is a small, production ready image without build tools or intermediate files.

N.

Named volume
A Docker managed storage volume referenced by a human readable name rather than a host path. Docker creates and manages the volume's location on the host; containers mount it by name. Named volumes survive container removal, are easy to back up with commands, and are portable across environments, preferred over bind mounts for persistent application data.

Non root user
A container best practice: running the application as a user with a UID other than 0 (root). If an attacker escapes the container process, a non root UID limits damage on the host. Created with USER in the Dockerfile (e.g., ).

O.

Orchestration
The automated management of container lifecycle across multiple hosts, including scheduling, scaling, health monitoring, rolling updates, and self healing. Kubernetes is the dominant orchestration platform; Docker Swarm is the simpler built in alternative. Orchestration abstracts away individual hosts so you think in terms of services and replicas.

OCI (Open Container Initiative)
An industry standards body that defines the Image Specification and Runtime Specification, ensuring containers built by any OCI compliant tool can be run by any OCI compliant runtime. Docker images have conformed to OCI specs since Docker 1.10+, making them interoperable with containerd, Podman, and other runtimes.

P.

PID 1
The first process started in a Linux environment (or container), which is special: it receives signals that no other process handles, and it is responsible for reaping orphaned child processes. When Docker starts a container, the ENTRYPOINT/CMD process is PID 1; if that process is a shell wrapper, signals may not be forwarded correctly. Using exec form or a proper init process avoids this pitfall.

Port publishing
Mapping a port on the host to a port inside the container, allowing external traffic to reach the container. Specified with on or the key in Compose. Publishing is separate from the EXPOSE instruction, which is documentation only.

Pull
The act of downloading an image (and its layers) from a registry to the local Docker daemon. Docker checks the local cache first and only downloads layers not already present. Pull is authenticated with for private registries.

Push
The act of uploading a locally built image (and its new layers) to a registry so others can pull it. Typically the final step in a CI/CD pipeline after building and testing.

R.

Registry
A server that stores and distributes Docker images. Docker Hub is the default public registry; others include GitHub Container Registry, AWS ECR, Google Artifact Registry, and self hosted options like Harbor. Images are identified by.

Repository
A named collection of images within a registry, typically corresponding to one application or library. A repository holds multiple tagged versions of the same image (e.g., ).

Restart policy
A per container rule telling Docker what to do when a container exits. Common policies: no (default, never restart), always (restart regardless of exit code), (restart only on non zero exit), (always restart unless manually stopped). Restart policies are set with on or in Compose.

Rolling update
An orchestration strategy that replaces running container replicas one (or a few) at a time, ensuring some instances remain available throughout. Kubernetes Deployments and Docker Swarm services both support rolling updates with configurable max surge and max unavailable parameters, enabling zero downtime releases.

RUN
A Dockerfile instruction that executes a command in a new layer on top of the current image and commits the result. It is most commonly used to install packages, compile code, or set up configuration. Chaining related commands with in a single RUN instruction keeps the layer count (and image size) smaller.

S.

Secret leakage
The accidental inclusion of sensitive data (API keys, passwords, certificates) in an image layer or build history. Because layers are permanent and content addressable, a secret written in one RUN layer and deleted in a later RUN still exists in the earlier layer and can be extracted. Mitigations: use mount (BuildKit), pass secrets at runtime via environment variables or volume mounts, and never use ARG/ENV for secrets.

Service
In Docker Compose (and Swarm), a named unit of work defined in that describes one application component, its image, ports, volumes, environment variables, and replica count. At runtime, Docker creates one or more containers to fulfill the service definition.

Service discovery
The mechanism by which containers in the same user defined network find each other by service or container name rather than by IP address. Docker embeds a DNS resolver so that containers can resolve sibling containers by their Compose service name (e.g., db) without hardcoded IPs.

Shell form
The plain string syntax for CMD, ENTRYPOINT, and RUN instructions. Docker passes the string to, enabling shell features like variable expansion and pipes. The downside: signals are delivered to the shell, not the application, which can break graceful shutdown.

SIGKILL
An uncatchable, unblockable Unix signal (signal 9) that immediately terminates a process. Docker sends SIGKILL after the stop timeout elapses if the container has not already exited. Because the process cannot catch or ignore it, there is no opportunity for cleanup.

SIGTERM
The default Unix signal (signal 15) Docker sends to PID 1 when you run or the orchestrator wants to stop a container. A well behaved application catches SIGTERM, finishes in flight work, closes connections, and exits. The container then has a configurable grace period (default 10 seconds) before SIGKILL is sent.

Slim image
A Docker Hub image variant (often tagged or ) that strips non essential OS packages compared to the full official image, reducing size and attack surface without going as far as distroless (the shell and common tools are usually retained). A sensible middle ground between convenience and minimalism.

T.

Tag
A human readable label attached to a specific image manifest within a repository (e.g., ). Tags are mutable pointers, latest today may resolve to a different image tomorrow, so pinning by digest is safer for reproducible deployments.

Tini
A tiny but correct init process designed to run as PID 1 in containers. It forwards signals to child processes and reaps zombie processes, solving both common PID 1 problems without requiring application changes. Docker has included tini as a built in init since a certain version (invoke it with ); it can also be installed explicitly in a Dockerfile.

tmpfs
A mount type that stores data in the host's memory rather than on disk, visible inside the container. Data in a tmpfs mount does not persist after the container stops and is never written to disk, making it suitable for sensitive temporary data or performance sensitive scratch space.

U.

Union filesystem
The layered storage driver (OverlayFS is the modern default on Linux) that merges multiple read only layers and a single writable layer into one coherent filesystem view. When a container reads a file, the driver returns it from the topmost layer that contains it; writes always go to the writable layer. This design enables layer sharing and copy on write semantics.

USER
A Dockerfile instruction that sets the user (and optionally group) for all subsequent RUN, CMD, and ENTRYPOINT instructions and for the container process at runtime. Best practice: create a dedicated non root user with and then switch to it with USER before the final CMD/ENTRYPOINT.

User defined network
A Docker network created explicitly with rather than using the default bridge. Containers on the same user defined network can reach each other by container name or Compose service name via embedded DNS, a feature not available on the default bridge network.

V.

Volume
A Docker managed storage abstraction that persists data beyond a container's lifetime. Docker distinguishes named volumes (managed by Docker, referenced by name) from bind mounts (host paths). Volumes can be backed by local disk or remote storage drivers (NFS, cloud block storage, etc.).

Vulnerability scan
The automated process of inspecting an image's software bill of materials (SBOM) against CVE databases to identify known security flaws in OS packages, language libraries, and other dependencies. Scanners (Trivy, Grype, Docker Scout, Snyk) assign severity ratings (critical, high, medium, low) to help teams prioritize remediation. See also Image scanning.

W.

WORKDIR
A Dockerfile instruction that sets the working directory for all subsequent RUN, CMD, ENTRYPOINT, COPY, and ADD instructions. If the directory does not exist, Docker creates it. Using WORKDIR instead of keeps the Dockerfile readable and avoids issues with shell state not persisting across layers.

Writable layer
The thin read write layer added on top of an image's read only layers when a container is created. All filesystem changes made inside the running container, new files, modifications, deletions, go here. This layer is ephemeral: it disappears when the container is removed. Persisting data requires volumes or bind mounts.

Z.

Zombie reaping
The cleanup of zombie processes, child processes that have exited but whose exit status has not yet been collected by a parent. In a normal OS, init (PID 1) reaps orphaned zombies. In a container whose PID 1 is a naive application that never calls waitpid, zombie accumulation can exhaust the process table. A proper init process (tini, dumb init) handles this automatically.

Last updated: 2026 06 13. Verify all version specific behavior and current defaults against the Docker documentation.
