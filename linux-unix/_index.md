# Linux/Unix — Systems Programming and Production Operations

> From "Linux is the thing inside my container" to "I know what the kernel is doing for me, and I can prove it when the box misbehaves."

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: the Unix model and the kernel boundary](./lessons/L01-the-unix-model-and-the-kernel-boundary.md)
- [L02: processes, fork/exec, and signals](./lessons/L02-processes-fork-exec-and-signals.md)
- [L03: file descriptors, pipes, and redirection](./lessons/L03-file-descriptors-pipes-and-redirection.md)
- [L04: the filesystem — inodes, links, and mounts](./lessons/L04-the-filesystem-inodes-links-and-mounts.md)
- [L05: users, groups, and the real security model](./lessons/L05-users-groups-and-capabilities.md)
- [L06: memory — virtual memory, page cache, and the OOM killer](./lessons/L06-memory-page-cache-and-the-oom-killer.md)
- [L07: networking — sockets, ports, and DNS](./lessons/L07-networking-sockets-ports-and-dns.md)
- [L08: observability — /proc, strace, and tracing](./lessons/L08-observability-proc-strace-and-tracing.md)
- [L09: namespaces and cgroups — what a container actually is](./lessons/L09-namespaces-and-cgroups.md)
- [L10: production debugging — the systematic method](./lessons/L10-production-debugging-the-systematic-method.md)

---

## An honest note on what this guide is

This guide exists because an application form asked how many years you have developed production software on Linux/Unix, and the honest answer was uncomfortable. So read this part first.

**This guide builds understanding. It does not manufacture years.** Working through all ten lessons will give you a correct mental model of the process model, the kernel boundary, the filesystem, memory, and what a container actually is. It will make you materially better at diagnosing a misbehaving box. It will not make it true that you have operated Linux in production for longer than you have, and no amount of study converts into experience you did not have.

The distinction that matters on an application form is between **understanding** and **exposure**:

- **Understanding** is what this guide gives you. You can explain why a container gets OOM-killed with no application logs, and you can prove it from `dmesg` and `memory.events`. That is real and it is yours to claim.
- **Exposure** is time spent responsible for systems that were breaking in ways you did not choose. That comes from carrying a pager, not from reading. This guide cannot give it to you.

What you can say honestly: you have shipped production software that runs on Linux, in containers, on AWS and Azure, for the span you have actually been doing that. You develop on Windows. You have working knowledge of the runtime environment and you are deepening it deliberately. That is a defensible, accurate, and frankly common answer for a full-stack engineer at your level. It is also a better answer than an inflated number that collapses in the first technical screen, because the interviewer's follow-up is not "how many years" — it is "tell me about a time it broke."

Read the guide so you have a real answer to the second question. Do not let it tempt you into a false answer to the first.

## Where this sits relative to the other guides

This guide covers the layer underneath the container. It deliberately does not duplicate:

- [Docker — Containers](../docker/_index.md) — image authoring, layers, Dockerfiles, Compose. L02 and L09 here explain *why* the PID-1 and overlayfs behaviours in that guide exist.
- [Kubernetes — Container Orchestration](../kubernetes/_index.md) — the orchestration layer. L06, L07, and L09 here explain what a `resources.limits` block actually does to a process.

Read this one when you want to know what is happening below the abstraction. Read those when you want to operate the abstraction.
