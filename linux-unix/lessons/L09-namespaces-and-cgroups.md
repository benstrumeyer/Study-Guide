# Namespaces and cgroups: What a Container Actually Is
> **There is no such thing as a container**: what you call a container is an ordinary Linux process wearing a set of kernel-maintained illusions, and once you can see the process on the host you can debug it like any other process.

**Tier:** Expert  ·  **Lesson handle:** Build a working "container" by hand with `unshare`, a rootfs, a veth pair, and a systemd scope with `cpu.max` — then find that same process in `ps aux` on the host.

---

## Intuition

You have been picturing a container as a small box. Something with walls. A tiny computer that Docker spins up, boots, and hands to your process. That picture is wrong in a way that will cost you a production incident, so let us kill it now. A container is not a box the process lives in. It is a set of lies the kernel tells the process about the world. The process is a completely normal Linux process — same `task_struct` in the kernel, same scheduler, same page tables, same syscall table as `sshd` and your shell. Nothing was created for it. The only difference is that when this particular process asks certain questions, the kernel answers differently than it would for your shell. "What processes exist?" — the kernel shows it four instead of three hundred. "What is mounted at `/`?" — the kernel shows it a different filesystem tree. "What network interfaces are there?" — the kernel shows it an `eth0` that does not exist on the host. Same kernel, different answers. That is all a namespace is: a scoped answer to a question about global state.

Now the second half. Namespaces control what a process can **see**. They do nothing about what it can **use**. A process in its own PID namespace with a lovely private view of the world can still eat 64 GB of RAM and peg every core on the box. That is what cgroups are for: cgroups are the meter and the breaker. They do not lie to the process at all — the process still thinks it has the whole machine — they simply enforce a ceiling on how much of it the process actually gets. Namespaces = perception. cgroups = consumption. Almost every container mystery you will ever debug lands cleanly in one bucket or the other, and knowing which bucket cuts your search space in half.

Hold that split, because it explains the single most confusing thing about containers: a process's perception and its allocation disagree, and nobody tells the process. Your Node app calls `os.cpus()`, gets 64, and sizes a worker pool to 64. Its cgroup allows it one CPU. Nothing lied — `os.cpus()` reads the host's CPU list because there is no CPU-count namespace, and the cgroup limit is a *rate*, not a *count*. That mismatch is where a huge share of production container pain comes from.

Here is the test that settles the argument. SSH to a Docker host running a container and run `ps aux`. Your container's process is right there in the list. Not a VM, not a hypervisor guest, not something you have to `docker exec` into to see. An ordinary row in `ps`, with an ordinary host PID, that you can `strace`, `gdb`, `kill -9`, or `renice` from the host without asking Docker anything. You can read its memory through `/proc/<pid>/mem`. You can inspect its open files in `/proc/<pid>/fd`. The kernel does not think a "container" exists — there is no container object anywhere in the kernel source. Docker invented the word; the kernel only knows processes, namespaces, and cgroups.

Which leads to the consequence that matters most: the kernel is **shared**. One kernel, one syscall table, one page cache, one set of kernel bugs. Your container does not have its own kernel the way a VM does — it is using yours. That is why containers start in 50 ms instead of 30 s (nothing boots — you fork a process), and it is why a kernel privilege-escalation CVE is a container escape. The isolation is real but it is not a wall; it is a shared kernel enforcing rules on itself, and every rule is only as good as the kernel code implementing it.

---

## What's actually happening

### One kernel, several processes, different lies

```
        ┌─────────────────────────────────────────────────────────────┐
        │   ONE Linux kernel — one syscall table · one scheduler      │
        │   one page cache · one set of CVEs · one uname -r           │
        └─────────────────────────────────────────────────────────────┘
             ▲                    ▲                      ▲
   ──────────┼────────────────────┼──────────────────────┼───────────
    host PID 1401         host PID 8842           host PID 8901
    sshd                  node   (nginx ctr)      postgres (ctr)
    ──────────────        ──────────────────      ──────────────────
    ns: mnt  [init]       ns: mnt  [4026532501]   ns: mnt  [..611]
        pid  [init]           pid  [4026532502]       pid  [..612]
        net  [init]           net  [4026532503]       net  [..613]
        uts/ipc [init]        uts/ipc [..504/505]     uts/ipc [..614/615]
        user [init]           user [init]  (!)        user [init]
    cgroup:               cgroup:                 cgroup:
     /system.slice/        /system.slice/          /system.slice/
       ssh.service           docker-ab12….scope      docker-cd34….scope
     cpu.max  max 100000   cpu.max  100000 100000  cpu.max  200000 100000
     memory.max  max       memory.max  536870912   memory.max  2147483648
```

Read that twice. Three ordinary processes, one kernel underneath all of them. `sshd` and `node` differ only in which namespace IDs they point at and which cgroup directory they sit in. Note `user [init]` on the containers — by default Docker does **not** use a user namespace, so container root *is* host root wearing a capability mask. That single line is why "container" and "security boundary" are not synonyms.

### The eight namespace types

| Namespace | Flag | Virtualises | See it lie |
|---|---|---|---|
| `mnt` | `CLONE_NEWNS` | mount table / filesystem tree | `cat /proc/mounts` |
| `pid` | `CLONE_NEWPID` | process ID numbering | `ps aux` |
| `net` | `CLONE_NEWNET` | interfaces, routes, ports, netfilter | `ip addr` |
| `ipc` | `CLONE_NEWIPC` | SysV IPC, POSIX message queues | `ipcs` |
| `uts` | `CLONE_NEWUTS` | hostname, domainname | `hostname` |
| `user` | `CLONE_NEWUSER` | uid/gid mapping, capabilities | `id`, `cat /proc/self/uid_map` |
| `cgroup` | `CLONE_NEWCGROUP` | the cgroup root you can see | `cat /proc/self/cgroup` |
| `time` | `CLONE_NEWTIME` | `CLOCK_MONOTONIC`, `CLOCK_BOOTTIME` | `uptime` |

Note what is *not* on that list: CPU count, kernel version, page cache, most sysctls. Those gaps are half the pitfalls below. Take the eight one at a time, on a real box:

```bash
sudo unshare --uts bash                      # uts: the cheapest possible lie
hostname totally-a-container; hostname       # totally-a-container
exit; hostname                               # your real hostname, untouched
sudo unshare --pid --fork --mount-proc bash  # pid: renumbering
ps aux                                       # 2 processes. bash is PID 1.  exit
sudo unshare --net bash                      # net: an empty network
ip addr                                      # a DOWN loopback. no route, no internet.
# time: the boot clock is a lie too (util-linux >= 2.38, CONFIG_TIME_NS)
sudo unshare --time --fork --boottime 604800 --monotonic 86400 --mount-proc bash
uptime                                       # "up 7 days" on a box booted an hour ago
```

That `--pid` demo is the whole lesson in two lines. You did not create a machine. You forked a process and told the kernel to renumber it.

### Namespaces are objects with handles

Namespaces live in the kernel as refcounted objects; `/proc/<pid>/ns/*` are magic symlinks acting as handles to them.

```bash
ls -l /proc/self/ns/           # net -> 'net:[4026531840]' — the inode IS the identity
lsns                           # every namespace on the box, and who is in it
CTR_PID=$(docker inspect -f '{{.State.Pid}}' myctr)
readlink /proc/$CTR_PID/ns/net # net:[4026532503]
readlink /proc/self/ns/net     # net:[4026531840] → different. Different network.
```

Two processes are in the same namespace exactly when those inode numbers match. That is the whole test.

A namespace dies when its last reference drops — its last process exits **and** nothing holds an open fd or a bind mount to it. That last clause is the trick behind `ip netns`: `mount --bind /proc/$$/ns/net /run/netns/demo` is a reference, so the namespace outlives every process in it. That is literally how `ip netns add` works, and why you can create a network namespace, put nothing in it, and find it there tomorrow.

`setns(2)` is the join operation: open the handle, hand the fd to the kernel, you are in. That is `nsenter`, and it is `docker exec`:

```bash
sudo nsenter -t $CTR_PID -m -u -i -n -p bash   # "inside" — same lies applied to your shell
```

You did not enter anything. You applied the same lies to yourself.

### PID namespace: one-way glass

Nesting is hierarchical and visibility is asymmetric: the host sees every process in every child namespace; a child sees nothing outside itself and cannot even name its parent's processes. A process has a PID *in every namespace it is nested under* — PID 1 inside is PID 8842 on the host, simultaneously, both real. So `docker inspect -f '{{.State.Pid}}' myctr` gives you 8842, and `kill -9 8842` destroys the container with no Docker involved.

This wires straight back to L02's PID-1 problem, and now you know *why* it bites. PID 1 in a namespace gets the real init treatment: the kernel does not apply default signal dispositions to it, so an unhandled `SIGTERM` is silently dropped instead of killing it. Your Node app was never written to be init — `docker stop` sends `SIGTERM`, nothing happens, ten seconds later you eat `SIGKILL` and lose in-flight requests. It also inherits orphan reaping; if it does not `wait()`, zombies pile up. That is what `--init` (a tiny `tini` at PID 1) and `exec`-form `ENTRYPOINT` (so your app *is* PID 1 with no shell swallowing signals) are actually for.

### Net namespace: why `localhost` is not the host's localhost

A network namespace gets its own interfaces, routing table, port space, conntrack, and firewall rules. A fresh one is empty — not even a working loopback. Connectivity is built by hand: `ip link add veth-h type veth peer name veth-c` makes a virtual cable, `ip link set veth-c netns demo` pushes one end through, `ip link set veth-h master docker0` plugs the other into the bridge. `docker0` is a software switch, so each container gets a veth pair — one end inside, one in the bridge. Outbound traffic is NAT'd by an nftables/iptables MASQUERADE rule; `-p 8080:80` is a DNAT rule, not a proxy. `iptables -t nat -L -n` on any Docker host shows the whole thing.

So: your container's `127.0.0.1` is a *different loopback device* from the host's. Both are real, both are called `lo`, they are unrelated. A DB on the host's `localhost:5432` is unreachable from your container's `localhost:5432` — not firewalled, just a different network. That is the #1 support ticket in containerland.

Kubernetes exploits the inverse. Every container in a pod is put in **one shared net namespace**, held open by the `pause` container — whose entire job is to sleep so the namespace's refcount never drops. That is why your app and its sidecar talk over `localhost`, and why two containers in a pod cannot both bind :8080. Same namespace, same port space, one lie shared by both.

### Mount namespace, pivot_root, and overlayfs

A mount namespace gives a process a private copy of the mount table. `pivot_root(2)` then swaps what `/` means and detaches the old root, so the host filesystem becomes genuinely unreachable — unlike `chroot`, which merely moves a pointer and is escapable from a process with `CAP_SYS_CHROOT`. The root filesystem itself is overlayfs — a union mount:

```
merged/  ← what the container sees (the mount point)
   ├── upper/  ← writable layer. one per container. all writes land here.
   └── lower/  ← read-only image layers, stacked. shared by every container of the image.
```

Reads fall through the stack top-down. Writes are copy-on-write: modify one byte of a 2 GB file in a lower layer and overlayfs **copies the entire file up first**. That is why the first write to a large file in a container is inexplicably slow and the second is instant, and why database-in-a-container-without-a-volume is a performance trap. It is also why the writable layer silently fills the host disk: `upper/` lives under `/var/lib/docker/overlay2` on the host's filesystem, so a container logging to a file inside itself is filling *your host's* disk and `docker ps` will never mention it. Volumes and bind mounts bypass overlayfs entirely — separate mounts in the container's mount namespace, no CoW, host speed. Image layering is the authoring-side view of the same mechanism → see `../../docker/_index.md`.

### User namespace: the only one that changes who you are

A user namespace maps uid/gid ranges between inside and outside; `uid_map` says "uid 0 inside = uid 100000 outside".

```bash
unshare -U --map-root-user bash  # no sudo needed — this is the point
id                               # uid=0(root)
cat /proc/self/uid_map           # 0  1000  1
touch /etc/passwd                # Permission denied. You are root over nothing.
```

You are root *in that namespace*; on the host you are still uid 1000. Your capabilities are real but only over objects owned by mapped uids. This is what makes **rootless containers** work (Podman by default; Docker via userns-remap): the whole stack runs as your normal user, container root maps to a subordinate uid from `/etc/subuid`, and a container escape lands the attacker as an unprivileged host user rather than root. As of 2026 rootless Podman is production-normal on RHEL/Fedora/Ubuntu, and kernel-native rootless overlayfs plus idmapped mounts have removed the old `fuse-overlayfs` performance penalty.

The honest security take: user namespaces are the single biggest real hardening win available here, and they are also historically one of the largest sources of local privilege-escalation CVEs, because they hand unprivileged users a large, complicated slice of kernel attack surface. Both facts are true. Use them; do not mistake them for a hypervisor.

### cgroups v2: the meter and the breaker

As of 2026 this argument is over. systemd v258 removed cgroup v1; RHEL 10, Ubuntu 26.04, and Kubernetes 1.36 will not boot or start on a v1 node. v2 is the only hierarchy you should learn. One unified tree at `/sys/fs/cgroup`; a process belongs to exactly one cgroup (in v1 it could be in a different one per controller — that mess is why v2 exists). Controllers are enabled top-down via `cgroup.subtree_control`, and the "no internal processes" rule means only leaves hold processes.

```bash
stat -fc %T /sys/fs/cgroup  # cgroup2fs → v2 unified. (tmpfs → v1, and you have a problem)
cat /proc/self/cgroup       # 0::/user.slice/user-1000.slice/session-3.scope
systemd-cgls                # the whole tree, as a tree
systemd-cgtop               # top(1), but per cgroup
```

The files that matter:

| File | Meaning |
|---|---|
| `cpu.max` | `$QUOTA $PERIOD` in µs. `100000 100000` = 1 CPU. `max 100000` = unlimited. |
| `cpu.max.burst` | µs of unused quota bankable for a burst. Default `0`. |
| `cpu.weight` | relative share (1–10000, default 100) — only bites *under contention*. |
| `cpu.stat` | `nr_periods`, `nr_throttled`, `throttled_usec` — **the throttling evidence** |
| `memory.max` | hard cap. Exceed it → OOM kill inside the cgroup. |
| `memory.high` | soft cap. Exceed it → heavy reclaim + throttling, no kill. |
| `memory.current` | bytes in use right now (includes page cache) |
| `memory.events` | `low high max oom oom_kill` counters — how you prove an OOM kill |
| `io.max` | per-device rbps/wbps/riops/wiops ceilings |
| `pids.max` | max processes — your fork-bomb defence |

Docker's `--cpus=1` writes `cpu.max`. `--memory=512m` writes `memory.max`. `--cpu-shares` writes `cpu.weight`. There is no magic under the CLI.

### CPU throttling: the most misdiagnosed problem in this entire space

`cpu.max` is not a CPU count. It is a **quota refilled every period**. `cpu.max = 100000 100000` means: every 100 ms, this cgroup may consume 100 ms of CPU time summed across all its threads. Not "one core's worth, smoothly" — *100 ms of budget*, and when it is gone, every thread in the cgroup is **frozen at the runqueue until the next period boundary**.

Now put a threaded runtime in there. Node with a worker pool. A .NET or JVM GC with parallel collector threads. Any request handler that fans out. A request arrives, eight threads run in parallel on eight physical cores for 12 ms of wall time. That is 96 ms of CPU time. Your budget was 100 ms. Twelve milliseconds into the period, you are done. **Your process is now completely frozen for the remaining 88 ms.** Not slow. Not descheduled-and-rescheduled. Stopped, doing nothing, holding your request open.

Now look at your dashboard. It samples CPU over 60 s. You used 100 ms out of every 100 ms period only when a request landed; averaged over a minute at moderate traffic you are at 30%. The graph says "CPU: 30% — plenty of headroom." Every instinct you have says *this is not a CPU problem*. Meanwhile p99 latency is 400 ms because a handful of requests each ate four or five 88 ms freezes back to back. This is why teams spend weeks chasing GC pauses, network timeouts, and "slow database" red herrings. The average is a lie because the enforcement window is 100 ms and your dashboard's window is 60,000 ms.

The evidence is one file:

```bash
cat /sys/fs/cgroup/system.slice/docker-<id>.scope/cpu.stat
# nr_periods 61200
# nr_throttled 24310          ← throttled in 40% of all periods
# throttled_usec 1980000000   ← 1,980 SECONDS of wall-clock freeze
```

`nr_throttled / nr_periods` is your throttle rate. Anything above a few percent on a latency-sensitive service is a live incident, no matter what the CPU graph says. `throttled_usec` is cumulative frozen time — divide its delta by the elapsed wall time to get "fraction of life spent frozen." In Kubernetes this is `container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total`; alert on it.

The fixes, in order of how often they are right:

1. **Shrink the thread pool to match the quota.** Usually the actual bug (see the next pitfall). Fewer threads means the same work drains the budget across more of the period instead of all at once.
2. **Raise the limit,** knowing you are buying period-headroom for burst, not "more CPU on average."
3. **Set `cpu.max.burst`** so unused quota from quiet periods banks for spiky ones — mainline, and designed for exactly this workload shape.
4. **Drop the CPU limit and use `cpu.weight` instead.** Contentious, and genuinely correct for many latency-sensitive services: weight only bites under real contention, so you get fair sharing without artificial freezing. Requires trusting your neighbours and your capacity planning.

### There is no CPU-count namespace

`nproc`, `os.cpus().length`, `Environment.ProcessorCount`, `runtime.NumCPU()` — all of these report the **host's** CPUs, because CPU count is not namespaced. Your cgroup quota is invisible to them. On a 64-core host with `--cpus=1`: Node sizes libuv's pool and your cluster workers from 64; the .NET thread pool and GC heaps size from 64; Go sets `GOMAXPROCS` from the host count unless you use `automaxprocs` or Go 1.25+'s cgroup-aware default. The JVM is the exception — modern JVMs read cgroup limits and set `ActiveProcessorCount` accordingly (`UseContainerSupport`, on by default).

Result: 64 threads fighting over 1 CPU of quota. They do not fail — they burn the whole 100 ms budget in the first few milliseconds and then all freeze together. **Oversized pools do not just waste memory; they manufacture throttling.** Set `UV_THREADPOOL_SIZE`, `DOTNET_ProcessorCount`, `GOMAXPROCS` explicitly from your limit, or read `/sys/fs/cgroup/cpu.max` at startup and size from it.

### systemd owns the tree — do not fight it

On any systemd box, systemd is the single writer of the cgroup hierarchy. It creates the slices, sets the values, and will silently overwrite anything you poke in by hand at the next daemon-reload. The rule is **delegation**: you get a subtree, systemd manages the rest. Read cgroupfs directly all day long — that is how you debug. Write it only inside a delegated subtree (`Delegate=yes`).

```bash
systemd-run --scope -p CPUQuota=50% -p MemoryMax=256M --user stress -c 4
systemctl set-property myservice.service CPUQuota=200% MemoryMax=4G   # persists
```

### What containers do NOT isolate

- **The kernel.** One kernel, one version, one syscall table, one set of CVEs. `uname -r` inside == outside, always.
- **Most of `/proc/sys`.** Only a subset is namespaced; many sysctls are global, which is why they are read-only in containers. Same for state that predates namespacing: `dmesg`, most of `/sys`, the keyring, parts of netfilter.
- **The page cache.** Shared — a noisy neighbour's reads evict your hot pages. `memory.current` includes page cache, which is why it looks alarmingly high and mostly is not.
- **The CPU scheduler and its caches.** Shared cores, shared L3.

That list *is* the answer to "why isn't a container a VM." A VM guest has its own kernel; an escape must break the hypervisor's tiny hardware-enforced interface. A container's escape surface is the entire Linux syscall interface — hundreds of calls, millions of lines. Seccomp shrinks it (Docker's default profile blocks ~44 syscalls), capabilities shrink it (14 of ~40 kept by default), AppArmor/SELinux shrink it, user namespaces shrink the blast radius. But that is defence in depth on a shared kernel, not a wall. A kernel LPE is a container escape, full stop.

When you actually need a VM boundary — untrusted code, hard multi-tenancy — use the tools that admit it: **gVisor** (a userspace kernel intercepting syscalls, ~150 syscalls of real surface, some perf cost), **Kata Containers** (a real lightweight VM per pod behind the OCI runtime interface), **Firecracker** (AWS's minimal VMM, ~125 ms boot, what Lambda and Fargate run on). Note the shape of that answer: every one of them is "put a kernel boundary back."

---

## The workflow (copy this)

Given a misbehaving container, stop reaching for `docker exec` and work from the host.

1. **Get the host PID.** `docker inspect -f '{{.State.Pid}}' <ctr>` (or `crictl inspect`, or just read it out of `ps aux`).
2. **Prove it is a process.** `ps -o pid,ppid,cmd -p $PID`. It is right there. It always was.
3. **List its namespaces.** `ls -l /proc/$PID/ns/` — diff the inodes against `/proc/self/ns/` to see which lies apply; `lsns -p $PID` for the readable version.
4. **Find its cgroup.** `cat /proc/$PID/cgroup` → `0::/system.slice/docker-<id>.scope`. Prefix `/sys/fs/cgroup` to get the directory.
5. **Read the meters, in this order.** `cpu.stat` (`nr_throttled`, `throttled_usec` → throttling), `memory.events` (`oom_kill` → it was OOM-killed, not "crashed"), `memory.current` vs `memory.max`, `pids.current` vs `pids.max`.
6. **Enter only the lies you need.** `nsenter -t $PID -n ss -tlnp` gives you the container's network view *with your host's tooling* — no `curl` in a distroless image required. `-m` for its filesystem, `-p` for its process view.
7. **Or skip entering entirely.** `strace -p $PID`, `perf top -p $PID`, `cat /proc/$PID/status`, `ls /proc/$PID/fd` all work from the host. The container cannot hide from the kernel.
8. **Only then look at Docker.** Docker is a bookkeeper; the kernel has the facts.

---

## Produce the artifact

Build a container with no container runtime. Run this on a real Linux box — a VM or an EC2 instance. WSL2 works, but it is itself a VM, which is a point we come back to.

```bash
#!/usr/bin/env bash
# handmade-container.sh — a container, from primitives.
set -euo pipefail

ROOT=/tmp/handmade; BRIDGE=hmbr0

# 1. A root filesystem. No Docker, no registry.
mkdir -p $ROOT/{bin,proc,sys,dev,old_root}
curl -sL https://busybox.net/downloads/binaries/1.35.0-x86_64-linux-musl/busybox -o $ROOT/bin/busybox
chmod +x $ROOT/bin/busybox
for c in sh ls ps ip cat hostname mount sleep id; do ln -sf busybox $ROOT/bin/$c; done
# (debootstrap --variant=minbase stable $ROOT  → a real Debian rootfs instead)

# 2. Host side of the network: a bridge and one end of a virtual cable.
sudo ip link add $BRIDGE type bridge 2>/dev/null || true
sudo ip addr add 10.99.0.1/24 dev $BRIDGE 2>/dev/null || true
sudo ip link set $BRIDGE up
sudo ip link add hmveth0 type veth peer name hmveth1
sudo ip link set hmveth0 master $BRIDGE; sudo ip link set hmveth0 up

# 3. The container: one process, six namespaces, a cgroup, a pivoted root.
sudo systemd-run --scope --unit=handmade \
     -p CPUQuota=20% -p MemoryMax=128M -p TasksMax=64 \
     unshare --mount --uts --ipc --net --pid --fork --mount-proc \
     /bin/sh -c '
        hostname handmade
        mount --bind '"$ROOT"' '"$ROOT"'; mount --make-private '"$ROOT"'; cd '"$ROOT"'
        pivot_root . old_root          # / now means our rootfs; host root detached
        umount -l /old_root
        mount -t proc proc /proc       # a proc that reflects OUR pid namespace
        ip link set lo up
        hostname; id; ps aux; ip addr; cat /proc/self/cgroup
        exec sleep 3600
     '
```

In a second host shell, plug the cable in, then look at the "container" from outside:

```bash
CPID=$(pgrep -f 'sleep 3600')

# finish the network: push the peer into its net namespace and address it
sudo ip link set hmveth1 netns $CPID
sudo nsenter -t $CPID -n ip addr add 10.99.0.2/24 dev hmveth1
sudo nsenter -t $CPID -n ip link set hmveth1 up
sudo nsenter -t $CPID -n ip route add default via 10.99.0.1
sudo nsenter -t $CPID -n ping -c1 10.99.0.1                 # it talks

# THE POINT:
ps aux | grep 'sleep 3600'      # there it is. An ordinary process. On your host.
lsns -p $CPID                   # the six lies, itemised
cat /proc/$CPID/cgroup          # /system.slice/handmade.scope
cat /sys/fs/cgroup/system.slice/handmade.scope/cpu.max      # 20000 100000
cat /sys/fs/cgroup/system.slice/handmade.scope/cpu.stat     # nr_throttled climbing
sudo kill -9 $CPID              # "container" destroyed. No runtime consulted.
```

### Step-by-step trace

| What you did | What it bought | What `docker run` calls it |
|---|---|---|
| busybox rootfs in `/tmp/handmade` | files to be root | the image (`FROM busybox`) — Docker stacks it via overlayfs; you flattened it |
| `unshare --mount` | private mount table; your mounts invisible to the host | always on |
| `--uts` + `hostname handmade` | own hostname | `--hostname` |
| `--ipc` | own SysV IPC / message queues | always on (`--ipc=host` to disable) |
| `--net` | empty network stack: own interfaces, ports, routes | `--network bridge` |
| `--pid --fork` | new PID namespace; `--fork` is required because `unshare` itself can't move — only children enter | always on |
| `--mount-proc` | a `/proc` reflecting the new PID ns, so `ps` shows 2 processes not 300 | Docker mounts proc in the image's `/proc` |
| `pivot_root` + `umount -l /old_root` | host filesystem genuinely unreachable — not `chroot`, which is escapable | how every OCI runtime sets up root |
| veth pair + bridge | a virtual cable into a software switch | `docker0` + a veth per container, plus NAT rules |
| `systemd-run -p CPUQuota=20% -p MemoryMax=128M -p TasksMax=64` | `cpu.max`, `memory.max`, `pids.max` in a delegated scope | `--cpus=0.2 --memory=128m --pids-limit=64` |
| *(not done)* | dropped capabilities, seccomp filter, LSM label | Docker drops ~26 caps, blocks ~44 syscalls via seccomp, applies AppArmor/SELinux |
| *(not done)* | `--user` / `uid_map` | rootless mode / userns-remap. Without it, container root **is** host root |

Those last two rows are the honest gap between your handmade container and a Docker one, and it is entirely security policy — not isolation mechanics. The isolation you built is the isolation Docker builds. Docker is a convenience layer over exactly these primitives plus a hardening profile and an image format. There is nothing else in the box, because there is no box.

---

## Pitfalls

**1. CPU throttling with a comfortable-looking average**

**Symptom:** p99 latency is 10× p50 and spiky. Your CPU dashboard reads 25–35%. Everyone concludes it is not CPU and starts blaming the database, the network, or GC. Weeks evaporate.

**What happens:** `cpu.max` enforces quota per 100 ms period, not smoothly. A multi-threaded burst (8 threads × 12 ms = 96 ms of CPU) exhausts a 1-CPU budget 12 ms into the period, and every thread in the cgroup is frozen for the remaining 88 ms. Averaged over your dashboard's 60 s window, that is ~30% utilisation. Both numbers are true. The average is measuring the wrong window — the freeze happens at a resolution your metrics pipeline cannot see. This is the single most misdiagnosed container problem there is.

**Fix:** Read `cpu.stat`. `nr_throttled/nr_periods` above ~1–5% on a latency-sensitive service means you are throttled, regardless of what the utilisation graph says; `throttled_usec` deltas tell you how much wall-clock time you spent frozen. Then: right-size thread pools to the quota (usually the real fix), set `cpu.max.burst` to bank unused quota for spikes, raise the limit for period-headroom, or drop the limit and use `cpu.weight`. Alert on the throttle ratio permanently — `container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total` in Kubernetes.

---

**2. `nproc` reports the host's CPUs and your runtime believes it**

**Symptom:** Your `--cpus=2` container on a 64-core host spawns 64 workers, uses more memory than expected, and throttles constantly.

**What happens:** CPU count is not namespaced — there is no lie told here. `os.cpus()`, `Environment.ProcessorCount`, `nproc`, and `runtime.NumCPU()` all read the host. The cgroup quota is a *rate*, not a *count*, and these APIs cannot see it. Node, .NET, and (pre-1.25) Go size pools from the host number. Oversized pools do not merely waste memory — they drain the quota faster and cause the throttling in pitfall 1.

**Fix:** Set it explicitly from the limit: `UV_THREADPOOL_SIZE`, `DOTNET_ProcessorCount`, `GOMAXPROCS` (or `go.uber.org/automaxprocs`). Modern JVMs handle it via `UseContainerSupport`. Or read `/sys/fs/cgroup/cpu.max` at startup and compute your own. Never trust a CPU count inside a container.

---

**3. Treating the container as a security boundary**

**Symptom:** "It runs in a container, so untrusted code is fine." Later: an escape.

**What happens:** Same kernel, same syscall table. Default Docker leaves container uid 0 as host uid 0 with a capability mask; a kernel LPE or a runtime bug turns that into host root. Seccomp/caps/LSM narrow the surface, but the surface is the entire Linux syscall API.

**Fix:** Run as non-root (`USER` in the Dockerfile), enable user namespaces (rootless Podman or Docker userns-remap), `--cap-drop=ALL` and add back only what you need, keep the seccomp profile, patch kernels. For genuinely untrusted code use a real boundary: gVisor, Kata, or Firecracker.

---

**4. `localhost` inside the container is not the host's localhost**

**Symptom:** "Connection refused" to a service that is demonstrably running and listening on the host.

**What happens:** The net namespace has its own loopback device. Both are called `lo`; they are unrelated. `127.0.0.1:5432` inside resolves to a `lo` where nothing is listening. The inverse bites too: a service binding `127.0.0.1` *inside* a container is unreachable from the host even with `-p`, because the DNAT rule delivers to the container's eth0 where nothing is listening.

**Fix:** Reach the host via `host.docker.internal`, the bridge gateway IP, or a service name on a user-defined network. Bind `0.0.0.0` inside containers, never `127.0.0.1`. In Kubernetes remember that pod containers *share* one net namespace (the `pause` container holds it), so sidecars genuinely do talk over localhost and cannot double-bind a port.

---

**5. The overlayfs writable layer fills the host disk**

**Symptom:** Host disk at 100%. `du -sh /` inside the container shows a few hundred MB. Nothing in `docker ps` explains it.

**What happens:** Every container write lands in its `upper/` dir under `/var/lib/docker/overlay2` — on the *host's* filesystem, bounded by nothing. A container writing logs to a file inside itself is filling your host's disk invisibly. CoW makes it worse: touching one byte of a large file copies the whole file up.

**Fix:** Volumes or bind mounts for anything that changes — they bypass overlayfs entirely. Log to stdout and let the runtime rotate. Watch `docker system df` and `du -sh /var/lib/docker/overlay2/*`; `docker system prune` reclaims dead layers.

---

**6. cgroup v1 vs v2 tooling mismatch**

**Symptom:** Your script `cat`s `/sys/fs/cgroup/cpu/cpu.cfs_quota_us` and gets "No such file." A monitoring agent reports zeros. Something refuses to boot.

**What happens:** As of 2026 this is settled and you are on the wrong side of it. systemd v258 removed v1; RHEL 10, Ubuntu 26.04, and Kubernetes 1.36 will not run on a v1 node. The names changed: `cpu.cfs_quota_us`/`cpu.cfs_period_us` → one `cpu.max`; `memory.limit_in_bytes` → `memory.max`; per-controller trees → one unified tree.

**Fix:** `stat -fc %T /sys/fs/cgroup` must say `cgroup2fs`. Write v2-only tooling; do not carry v1 fallbacks forward. If you inherit a v1 box, migrating it is a prerequisite for every 2026-era upgrade, not optional cleanup.

---

**7. Writing cgroupfs directly on a systemd box**

**Symptom:** You `echo` a value into a cgroup file, it works, then it silently reverts — often at the next `daemon-reload` or unit restart. Or you create a cgroup and systemd deletes it.

**What happens:** systemd is the single writer of the hierarchy and reconciles it against unit state. Anything you poke in outside a delegated subtree is unowned and gets clobbered without a log line.

**Fix:** Go through systemd: `systemd-run --scope -p CPUQuota=…`, `systemctl set-property unit CPUQuota=200% MemoryMax=4G`, or unit-file directives. To manage a subtree yourself, ask for it with `Delegate=yes` and stay inside it. Reading cgroupfs is always fine and is how you debug.

---

**8. `--privileged` as a debugging habit that ships to prod**

**Symptom:** Something failed with a permissions error, `--privileged` fixed it, and the flag is now in your compose file or Helm chart forever.

**What happens:** `--privileged` disables essentially all of it at once — every capability granted, seccomp off, AppArmor off, all host devices exposed. Container root becomes host root with the safeties removed and escape is a documented one-liner. It usually got added to fix exactly one thing: a mount, a sysctl, `ptrace`, raw sockets.

**Fix:** Find the single capability — `--cap-add=NET_ADMIN`, `--cap-add=SYS_PTRACE`, a targeted `--device`, a specific `--sysctl`. Use `strace` or audit logs to see which permission was actually denied. To debug a running container, use an ephemeral debug container sharing its namespaces (`kubectl debug`, `docker run --pid=container:x --net=container:x`) rather than privileging the workload. Ban `privileged: true` in CI policy — it is one grep.

---

## Coming from Windows

Your dev machine is not doing what you think it is doing, and it is worth being precise about it.

**Docker Desktop on Windows runs a real Linux VM.** When you `docker run nginx` on your box, WSL2 boots a genuine Linux kernel (Microsoft-built, `uname -r` shows something like `5.15.x-microsoft-standard-WSL2` or newer) inside a lightweight Hyper-V VM, and *that* kernel creates the namespaces and cgroups. So your "Linux container on Windows" is: a Linux process, in namespaces, in a cgroup, in a Linux kernel, in a VM, on Windows. Every word of this lesson applies — one layer down from where you were looking. `wsl -d docker-desktop` drops you into that VM and you can run `lsns`, `systemd-cgls`, and every command above against your actual containers.

**That VM boundary is why your bind mounts are slow.** Mounting `C:\Users\ben\repos\...` into a container crosses the VM boundary via a 9p/virtio-fs network filesystem translating Windows filesystem semantics to Linux ones. Every `stat` is an RPC. `node_modules` has 40,000 files, so `npm install` and webpack crawl. Worse, inotify does not propagate cleanly across it, so your file watcher misses changes and falls back to polling — which is why HMR "randomly stops working." **The fix is to stop crossing the boundary**: keep the repo inside the WSL2 filesystem (`\\wsl$\Ubuntu\home\ben\repos`, not `/mnt/c/...`), open it with VS Code's WSL remote, and run the container against a path that is native Linux on both sides. This is not a tuning problem; it is a "you are doing filesystem calls over a network" problem.

**Windows containers are a different design, not a port.** Windows has no fork-and-namespace lineage — process creation is `CreateProcess`, not `fork`, and there is no `clone(2)` flag family to inherit from. Isolation is built on **Server Silos**: a kernel-level extension of Job Objects that virtualises the object manager namespace, the registry, and the filesystem view for a process group. Conceptually parallel to namespaces, architecturally unrelated. Job Objects themselves are the partial cgroup analogue — they cap CPU rate, working-set memory, process count, and I/O for a process tree, genuinely similar to `cpu.max`/`memory.max`/`pids.max`. Silos are built on top of them, so the "meter" and the "lie" are more entangled than Linux's clean namespace/cgroup split.

**The kernel-version rule is the real difference.** Linux keeps a stable syscall ABI, so a 2016-era CentOS container runs fine on a 2026 kernel — that is why one Linux kernel serves every container on the box. Windows does not promise that between builds: a Server 2019 container image expects Server 2019 kernel internals. Process isolation therefore requires host/container build matching, and when they do not match you get **Hyper-V isolation** — each container gets its own utility VM with its own kernel. That is the default for Windows containers on Windows client SKUs. So "Windows containers on Windows 11" are also, usually, containers-in-VMs.

Net: on Windows, whether you run Linux or Windows containers, there is a VM in the picture. Know that it is there, know it is why your I/O is slow, and know that your Linux CI runner and your production node do not have it.

---

## Terms used

- **Namespace** — a kernel mechanism scoping a global resource so processes inside see a private instance. Eight types: mnt, pid, net, ipc, uts, user, cgroup, time.
- **cgroup** — a kernel mechanism accounting for and limiting a process group's resource *consumption*. Namespaces limit sight; cgroups limit use.
- **cgroups v2 / unified hierarchy** — the single-tree design where a process belongs to exactly one cgroup with all controllers. The only supported version as of 2026.
- **`clone(2)` / `unshare(2)` / `setns(2)`** — create a process in new namespaces / move yourself into new ones / join existing ones via an fd. `docker run` is roughly clone; `docker exec` is setns.
- **`/proc/PID/ns/*`** — magic symlinks that are handles to a process's namespaces. Matching inode = same namespace. Bind-mounting one keeps it alive with no processes in it.
- **`pivot_root(2)`** — replaces the mount namespace's root and detaches the old one, making the host filesystem unreachable. Unlike `chroot`, not escapable.
- **overlayfs** — the union filesystem behind images: read-only `lower` layers + one writable `upper` per container, presented as `merged`, copy-on-write on first write.
- **veth pair / pause container** — a virtual cable into a host bridge; and the do-nothing process that holds a Kubernetes pod's shared net namespace open so its containers share localhost.
- **user namespace / uid_map** — maps uids between inside and outside. `0 100000 65536` means container root is host uid 100000. The basis of rootless containers.
- **`cpu.max`** — `$QUOTA $PERIOD` in µs. A refillable budget per period, not a CPU count. Exhausting it freezes every thread in the cgroup until the next period.
- **CFS throttling** — that freeze. Counted in `cpu.stat` as `nr_throttled` (periods) and `throttled_usec` (wall-clock time frozen). `cpu.weight`, by contrast, only binds under contention and cannot throttle.
- **Delegation** — systemd handing ownership of a cgroup subtree to another process (`Delegate=yes`). Outside one, systemd is the only legitimate writer.
- **Server Silo** — the Windows kernel construct providing container isolation, built on Job Objects. A rough analogue to namespaces with no shared lineage.

---

## Going deeper

### Immediately relevant
- [namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html) — the authoritative index of all eight types; read it before any blog post.
- [Control Group v2 — kernel docs](https://docs.kernel.org/admin-guide/cgroup-v2.html) — the normative spec for every file in this lesson; `cpu.max`/`memory.high` semantics come from here.
- [CFS Bandwidth Control — kernel docs](https://docs.kernel.org/scheduler/sched-bwc.html) — quota/period/burst mechanics from the source; the throttling section is short and worth memorising.
- [pid_namespaces(7)](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html) — the exact PID-1 signal semantics behind L02's problem.
- [Docker guide `_index.md`](../../docker/_index.md) — the image-authoring side of overlayfs: layer ordering, cache, and why the writable layer matters.

### Variations worth building
- Extend `handmade-container.sh` with `--user` and a `uid_map` write; confirm container root is uid 100000 on the host via `ps -o user`.
- Add a seccomp filter and a capability drop, then `strace` a blocked syscall to see what Docker's default profile actually buys you.
- Reproduce the throttling incident on purpose: a 16-thread busy-loop under `systemd-run -p CPUQuota=100%`, watch `nr_throttled` climb while `top` reports ~1 core, then set `cpu.max.burst` and watch it change.
- Build a two-container "pod" by hand: one process in a net namespace, `nsenter -n` a second into it; confirm they share `localhost` and cannot both bind :8080.
- Run the same image under `runsc` (gVisor) and diff `uname -r`, `dmesg`, and syscall latency against runc.

### Further reading
- [Namespaces in operation — Michael Kerrisk, LWN (7-part series)](https://lwn.net/Articles/531114/) — the canonical explanation, by the man-pages maintainer, with C examples. Old; the mechanics have not changed.
- [user_namespaces(7)](https://man7.org/linux/man-pages/man7/user_namespaces.7.html) — uid_map rules and capability semantics; dense, but ground truth for rootless.
- [Rootless Containers](https://rootlesscontaine.rs/) — the umbrella site for the userns/subuid/idmapped-mounts stack, kept current.
- [gVisor docs](https://gvisor.dev/docs/) — the userspace-kernel argument, made by people who had to make it at scale.
- [About cgroup v2 — Kubernetes](https://kubernetes.io/docs/concepts/architecture/cgroups/) — the migration state of the world and what k8s 1.36 requires.

### Bridge to L10

You can now find any container's process, namespaces, and resource meters from the host — which means you have removed containers as a category of mystery. What is left is the harder skill: a box is misbehaving and you do not yet know whether it is CPU, memory, disk, network, or a lie somebody told you in a dashboard. L10 is the systematic method — USE, the tool order, the discipline of measuring before theorising — so that "the service is slow" becomes a bounded search instead of a week.
