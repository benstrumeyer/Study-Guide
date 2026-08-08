# Users, Groups, and the Real Security Model
> **The kernel has never heard of your username**: identity on Linux is a pair of integers, and almost every confusing permission bug you will hit is a place where the integer and the name disagree.

**Tier:** Intermediate  ·  **Lesson handle:** Make a non-root process bind port 80 by granting one capability instead of making it root — and be able to explain, when something returns EACCES, which of the four independent checks actually denied you.

---

## Intuition

Think about how a nightclub does identity. The bouncer does not know your name. The bouncer knows a number on a wristband. Somewhere in a back office there is a ledger mapping wristband #1000 to "Ben", but the bouncer never reads it — checks happen against the number, and the number alone. If the ledger burns down, the door still works perfectly. Everyone still gets in or refused exactly as before. The only thing that breaks is the ability to *print a nice guest list*.

That is the entire relationship between the Linux kernel and `/etc/passwd`. The kernel stores a uid (an integer) on every process and an owning uid on every file, and permission checks compare integers. `/etc/passwd` is the back-office ledger, and it lives in **userspace** — it is just a text file that libraries read when a program wants to render a number as a word. This is why a container started with `--user 1000` and no matching passwd entry runs completely fine, reads and writes files, opens sockets, does its job — and yet `whoami` fails with "cannot find name for user ID 1000". Nothing is broken. You asked for a name lookup and there is no ledger row. The bouncer does not care.

Now extend the analogy across a wall. Your host machine has its own ledger. The container image ships its own ledger. Same wristband numbers, different back offices. When you bind-mount a host directory into a container, the *files* cross the wall but the *ledger does not*. A file owned by uid 1000 on the host — "ben" in the host's ledger — appears inside the container as owned by uid 1000, which the container's ledger might call "node", or "app", or nothing at all. The number is preserved perfectly. The name is fiction on both sides. This single fact is the root cause of nearly every volume-permission incident you will ever debug.

Then there is root. You have been taught root is magic — the superuser, the one who can do anything. Drop that. Root is uid 0, and uid 0 is an *integer the kernel special-cases* in a pile of `if` statements. For a long time it was all-or-nothing: uid 0 skipped every check, uid 1000 skipped none. Capabilities were the fix. They shattered the monolithic power of uid 0 into roughly forty separate permissions — bind a low port, send raw packets, mount filesystems, change file ownership — each grantable independently. Root is now, mechanically, "a process holding all the capabilities." Take them away and uid 0 can do very little.

Here is the reframe that makes the rest of the lesson click: a permission check is not one check. It is a **gauntlet of independent gates, ANDed together**. Classic uid/gid/mode bits (DAC) is gate one. Capabilities is gate two. An LSM like SELinux or AppArmor is gate three. Seccomp is gate four. Every gate must say yes. Any gate can say no, and most of them say no with the *same* error code — EACCES or EPERM — while writing their reason somewhere you are not looking. This is why "the mode bits are obviously right and it still fails" is such a common and maddening experience. The mode bits were right. A different gate closed.

The practical skill this lesson builds is not memorizing capability names. It is the triage instinct: when you get EACCES, know that four things could have denied you, and know the one command that interrogates each.

---

## What's actually happening

### Identity is integers

Every process carries a set of credentials. Run `id` and you get something like `uid=1000(ben) gid=1000(ben) groups=1000(ben),27(sudo),999(docker)`.

The names in parentheses are `id` being polite — it resolved them through NSS (`/etc/nsswitch.conf` → `/etc/passwd`, LDAP, whatever). The kernel only ever stored `1000`, `1000`, and the group list `{1000, 27, 999}`.

Prove it. `-n` on `ls` means "do not resolve names":

```bash
ls -l  /data   # -rw-r--r-- 1 ben  ben   0 Jul 16 10:00 file
ls -ln /data   # -rw-r--r-- 1 1000 1000  0 Jul 16 10:00 file
```

`ls -ln` shows you what the kernel actually knows. `ls -l` shows you the ledger's interpretation. **When debugging anything that crosses a container or NFS boundary, always use `ls -ln`** — names lie across boundaries, numbers do not.

That `groups=...,999(docker)` line is worth a pause. Membership in the `docker` group means you can talk to the Docker socket, which means you can start a container with `--privileged -v /:/host` and read or write any file on the machine. The docker group is root, spelled differently. It is not a security downgrade from `sudo`; it is a lateral move with worse auditing.

### Real, effective, and saved uid

A process does not have "a uid". It has three:

- **Real uid (ruid)** — who you *are*. Who launched this.
- **Effective uid (euid)** — who the kernel *checks against*. This is the one that matters for permission decisions.
- **Saved uid (suid)** — a parking spot, so a process that temporarily drops privilege can pick it back up.

Normally all three are equal. They diverge when you run a **setuid binary**: a file with the `s` mode bit whose euid becomes the file's *owner* on exec, while ruid stays you. `ls -l /usr/bin/sudo` shows `-rwsr-xr-x root root` — that `s` where `x` should be is the setuid bit.

You (ruid 1000) exec `sudo`, and it runs with euid 0. That is how an unprivileged user performs a privileged action. It is also a permanently load-bearing security problem: the entire safety of the system now rests on that binary correctly policing its own arguments and environment. Historically, that has gone badly and repeatedly. The modern instinct is **to delete setuid bits, not add them**.

### Capabilities: root, disassembled

Since Linux 2.2, the powers of uid 0 are split into ~40 discrete **capabilities**. Some you will actually meet:

| Capability | Grants |
|---|---|
| `CAP_NET_BIND_SERVICE` | Bind sockets to ports below 1024 |
| `CAP_NET_RAW` | Raw and packet sockets (what `ping` wants) |
| `CAP_CHOWN` / `CAP_SETUID` / `CAP_SETGID` | Change file ownership / arbitrarily change process uid/gid |
| `CAP_DAC_OVERRIDE` | Skip all file mode-bit checks — effectively "ignore gate one" |
| `CAP_SYS_PTRACE` | Attach to and read the memory of other processes |
| `CAP_SYS_ADMIN` | The junk drawer. See below. |

`ping` is the canonical worked example, and the story is longer than most write-ups admit. `ping` used to be setuid-root purely because it needed a raw socket. That was absurd overkill — full root to send an ICMP echo. So it was changed to carry a **file capability** instead: `cap_net_raw+ep`, granting exactly the one power and nothing else. That is the standard "capabilities replaced setuid" narrative, and it is a genuinely good illustration of the principle.

The current reality moved once more. The kernel gained unprivileged ICMP *datagram* sockets, so `ping` can work with no capability at all — provided your gid falls inside the `net.ipv4.ping_group_range` sysctl. Recent `iputils` releases dropped the setcap on that assumption, which promptly broke `ping` in containers and network namespaces where that sysctl still defaults to `0 1` (root only). Check yours with `getcap /usr/bin/ping` (may print `cap_net_raw=ep`, or nothing at all) and `sysctl net.ipv4.ping_group_range`.

The lesson generalizes: the trajectory is setuid → capability → *no privilege needed, gated by a sysctl instead*. Each step is narrower than the last.

### The five capability sets

A thread carries five sets, and this is where people get lost. Read them as answers to five different questions:

- **Permitted (P)** — the ceiling. What you *may* switch on.
- **Effective (E)** — what the kernel checks *right now*. The live set.
- **Inheritable (I)** — what may survive `execve` **if the target file also asks for it**. Weaker than the name suggests.
- **Bounding** — a per-thread ceiling on what any `execve` can ever add. Dropping from it is one-way.
- **Ambient** — added in Linux 4.3 to fix a real gap: capabilities that survive `execve` for *unprivileged* programs with no file caps. Invariant: nothing can be ambient unless it is both permitted and inheritable.

Inspect them:

```bash
capsh --print                     # decoded, human-readable, for the current shell
getpcaps $$                       # the sets of a given pid
grep Cap /proc/self/status        # raw hex bitmasks
capsh --decode=0000003fffffffff   # turn a hex mask back into names
```

The reason **Ambient** exists is the trap in Pitfall 4 below: setting a capability on a shell and then exec'ing your program loses it, because plain `execve` recomputes the sets from the *file's* attributes:

```
P'(permitted) = (P(inheritable) & F(inheritable)) | (F(permitted) & P(bounding)) | P'(ambient)
P'(effective) = F(effective) ? P'(permitted) : P'(ambient)
```

If the file has no capabilities (`F` all zero) and you have no ambient set, both sides collapse to zero. Your capability evaporated at exec. That formula is the whole mystery.

### Where the checks actually live

This is the mental model to keep. Four independent gates, all ANDed:

```
   syscall: bind(fd, :80)  /  open("/data/x", O_WRONLY)
                  |
                  v
   +-------------------------------------------------+
   | GATE 1: DAC       uid/gid/mode bits, POSIX ACLs  |
   | "does euid/egid match owner/group/other perms?"  |
   |  inspect: ls -ln, id, namei -l, getfacl          |
   +-------------------------------------------------+
                  | pass
                  v
   +-------------------------------------------------+
   | GATE 2: CAPABILITIES                             |
   | "is the needed cap in the EFFECTIVE set?"        |
   |  (CAP_DAC_OVERRIDE can retroactively pass G1)    |
   |  inspect: capsh --print, getpcaps, getcap        |
   +-------------------------------------------------+
                  | pass
                  v
   +-------------------------------------------------+
   | GATE 3: LSM       SELinux / AppArmor             |
   | "does policy allow this subject -> object?"      |
   |  ORTHOGONAL to G1/G2. Denies silently.           |
   |  inspect: getenforce, aa-status, ausearch, dmesg |
   +-------------------------------------------------+
                  | pass
                  v
   +-------------------------------------------------+
   | GATE 4: SECCOMP-BPF                              |
   | "is this syscall number even callable?"          |
   |  inspect: grep Seccomp /proc/<pid>/status        |
   +-------------------------------------------------+
                  | pass
                  v
               ALLOWED

   ANY gate says no -> EACCES / EPERM -> all four look identical
                       from inside your application's logs.
```

Internalize the last line. Your Node app logs `EACCES: permission denied, open '/data/x'` and that string is compatible with all four gates. The triage workflow below exists to disambiguate them.

### no-new-privs

`PR_SET_NO_NEW_PRIVS` — set via `prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0)` — is a one-bit promise: after this, `execve` can never grant privileges you did not already have. Setuid bits stop changing uid. File capabilities stop expanding your permitted set.

Three properties matter. It is **inherited** across fork/clone/execve. It **cannot be unset** — one-way, by design, or it would be trivially bypassable. And it is a **precondition for unprivileged seccomp**: an unprivileged user may only install a seccomp filter if no_new_privs is set, because otherwise you could install a filter that lies to a setuid binary you then exec.

In Docker: `--security-opt no-new-privileges:true`. In Kubernetes: `securityContext.allowPrivilegeEscalation: false`. Turn it on essentially always. The cost is that setuid binaries inside the container stop working, which is usually a feature — see Pitfall 6.

### Seccomp

Seccomp-bpf filters syscalls by number and argument, before the syscall runs. Docker ships a **default profile applied to every container** — an allowlist that blocks roughly 44 of 300+ syscalls, tuned to keep essentially all normal applications working while removing exotic attack surface. You almost never need to touch it. The important thing is knowing it is there, so that when something exotic (an old glibc, a debugger, a container runtime inside a container) fails bizarrely, `--security-opt seccomp=unconfined` is a *diagnostic* — confirm the hypothesis, then write a narrow profile. Never ship unconfined.

### LSMs: the orthogonal gate

SELinux and AppArmor are **Linux Security Modules** — a second permission system, label-based, that runs *after* DAC passes and can veto. This is the source of the most disorienting bug in the lesson: mode bits are `0666`, you are the owner, and you still get EACCES.

The Docker symptom is famous. Bind-mount a host dir on a SELinux system (RHEL, Fedora, CentOS, Rocky) and reads fail with permission denied despite perfect ownership — because the host files carry a label the container's domain cannot read. The fix is `:z` or `:Z` on the mount (`-v /data:/data:z`), which relabels. The *diagnosis* is:

```bash
getenforce                       # Enforcing | Permissive | Disabled
sudo ausearch -m AVC -ts recent  # the denial, with the exact labels involved
sudo dmesg | grep -i -E 'avc|apparmor'   # aa-status for AppArmor (Debian/Ubuntu)
```

`setenforce 0` proves the hypothesis in one second. It is never the fix.

### uid mapping and rootless

Defer the namespace mechanics to L09 — but you need one fact now to solve volume permissions. A **user namespace** maps a uid range inside to a *different* uid range outside. In rootless Docker/Podman, container-uid 0 maps to your host uid (say 1000), and container-uid 1000 maps to somewhere up in the 100000+ range allocated to you in `/etc/subuid`. So a file your rootless container creates as its "root" lands on the host owned by *you*, and a file it creates as uid 1000 lands owned by uid 100999 — which the host ledger calls nothing at all, and `ls -l` renders as a bare number.

Standard (rootful) Docker uses no user namespace by default: container uid 1000 **is** host uid 1000, literally the same integer, no translation. That is the direct-collision case in Pitfall 1, and also why "container root ≈ host root if it escapes" is not hyperbole. Container-uid 0 with a mounted host path writes host files as host-uid 0.

See `../../docker/_index.md` and `../../kubernetes/_index.md` for the runtime-specific configuration.

### sudo, sudoers, PAM

`sudo` is a setuid-root binary that consults `/etc/sudoers` (edit only with `visudo`, which syntax-checks — a broken sudoers file can lock you out) and authenticates through **PAM**, the pluggable stack in `/etc/pam.d/` that decides *how* auth happens (password, SSH agent, Yubikey, LDAP). Two things worth knowing: `sudo` resets the environment by default (which is why `sudo make install` may not see your `PATH`), and `NOPASSWD: ALL` for a user is equivalent to giving them uid 0 with extra steps.

```
# /etc/sudoers  —  user/group  host = (runas-user:runas-group)  tags:  command
ben       ALL=(ALL:ALL) NOPASSWD: /usr/bin/systemctl restart nginx
%docker   ALL=(ALL:ALL) ALL
```
The narrow line grants one command with no password; the group line is the `NOPASSWD: ALL`-equivalent — full root, no prompt, for anyone in `docker`.

### chmod 777 is a smell

`chmod 777` says "I do not know which identity needs this, so I am granting it to every identity." It is a diagnosis abandoned mid-sentence. It also does not survive scrutiny: on a shared host it means any compromised process — any other container, any web app — can rewrite your files. And it very often does not even *work*, because the thing denying you was gate 3, not gate 1.

The correct tool is **group ownership plus a setgid directory**:

```bash
sudo groupadd appdata
sudo usermod -aG appdata ben
sudo usermod -aG appdata www-data
sudo chgrp -R appdata /srv/data
sudo chmod -R 2775 /srv/data      # leading 2 = setgid; then rwx/rwx/r-x
sudo setfacl -d -m g:appdata:rwx /srv/data   # default ACL, for restrictive umasks
```

Setgid on a *directory* means every file created inside inherits the directory's group rather than the creator's primary group. That is what makes shared-write actually stick instead of decaying back to chaos on the next deploy.

---

## The workflow (copy this)

"I got EACCES. What is actually denying me." Do these in order — each step eliminates one gate.

1. **Establish who you are.** `id` — inside the container, not on the host. Note the *numbers*. If `whoami` errors but `id` works, that is the missing-passwd-entry case and is harmless on its own.

2. **Look at the object in numbers, not names.** `ls -ln <path>`. Compare integers to step 1. Mismatch here across a bind mount is the answer ~60% of the time.

3. **Check the whole path, not the leaf.** `namei -l /srv/data/app/file.db`. You need `x` on *every* directory in the chain. A `700` directory three levels up denies you a world-readable file, and `ls -l` on the file itself tells you nothing about it. This is the single most under-used command in the list.

4. **Check capabilities.** `capsh --print`, `getpcaps $$`, `getcap /path/to/binary`. If the operation is privileged (low port, raw socket, mount, chown) rather than file-permission-based, gates 1 and 2 are different questions — a perfect `ls -ln` is irrelevant.

5. **Check the LSM.** `getenforce` (SELinux) or `aa-status` (AppArmor). If Enforcing, `sudo ausearch -m AVC -ts recent` or `sudo dmesg | grep -i -E 'avc|apparmor'`. An AVC denial timestamped to your failure is a confession. To *confirm* only: `setenforce 0`, retry, `setenforce 1`. Then fix it properly with `:z` on the mount or a policy module.

6. **Check seccomp.** `grep Seccomp /proc/<pid>/status` (`2` = filtered). If the failure is an exotic syscall rather than a file op, retry with `--security-opt seccomp=unconfined` as a *diagnostic*.

7. **Ask the kernel directly.** When the above disagree, stop guessing: `strace -f -e trace=%file ./myapp 2>&1 | grep -E 'EACCES|EPERM'` (or `-p <pid>` to attach). This prints the exact path and the exact errno. `EACCES` skews toward gate 1/3; `EPERM` skews toward gate 2/4. Not a rule, but a useful prior.

8. **Fix the identity, not the mode.** Match uids across the boundary, or grant the one capability. If your fix is `chmod 777` or `--privileged`, you have found a workaround, not a cause.

---

## Produce the artifact

A server that binds port 80 as a non-root user. It fails, then works, with no setuid and no root.

```go
// bind80.go  —  build: go build -o bind80 bind80.go
package main

import (
	"fmt"
	"net"
	"net/http"
	"os"
)

func main() {
	fmt.Printf("uid=%d euid=%d gid=%d\n", os.Getuid(), os.Geteuid(), os.Getgid())
	ln, err := net.Listen("tcp", ":80")
	if err != nil {
		fmt.Fprintf(os.Stderr, "bind :80 failed: %v\n", err)
		os.Exit(1)
	}
	fmt.Println("bound :80 — serving")
	http.Serve(ln, http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "hello from a non-root process on port 80")
	}))
}
```

Run it as yourself:

```bash
$ go build -o bind80 bind80.go
$ id -u
1000
$ ./bind80
uid=1000 euid=1000 gid=1000
bind :80 failed: listen tcp :80: bind: permission denied
```

That is gate 2 refusing you. No file is involved; no `chmod` anywhere can help. Grant exactly one capability:

```bash
$ sudo setcap cap_net_bind_service=+ep ./bind80
$ getcap ./bind80
./bind80 cap_net_bind_service=ep

$ ./bind80
uid=1000 euid=1000 gid=1000
bound :80 — serving
```

Still uid 1000. Not setuid. It holds one capability out of ~40 and zero others — verify from another shell with `getpcaps $(pgrep bind80)`, which prints `cap_net_bind_service=ep` and nothing else. Compare that to what setuid-root would have given you: everything. Remove it with `sudo setcap -r ./bind80`.

The modern alternative needs no capability at all — lower the privileged-port boundary in this network namespace:

```bash
$ sudo sysctl net.ipv4.ip_unprivileged_port_start=80
$ ./bind80          # works, with no capability whatsoever
```

Note that Docker and Podman already set this to `0` inside each container's network namespace, which is why binding :80 in a container as a non-root user often "just works" and people wrongly conclude `NET_BIND_SERVICE` is unnecessary everywhere. On a plain VM, or under Kubernetes (which does not default it), it is very necessary.

### The container equivalent

```dockerfile
FROM golang:1.24 AS build
WORKDIR /src
COPY bind80.go .
RUN CGO_ENABLED=0 go build -o /bind80 bind80.go

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends libcap2-bin \
    && rm -rf /var/lib/apt/lists/*
COPY --from=build /bind80 /usr/local/bin/bind80
# File capability on the binary — survives exec regardless of who runs it.
RUN setcap cap_net_bind_service=+ep /usr/local/bin/bind80
# A real uid AND a real passwd entry, so `whoami` works and nothing is root.
RUN groupadd -g 1000 app && useradd -u 1000 -g 1000 -m app
USER 1000:1000
EXPOSE 80
ENTRYPOINT ["/usr/local/bin/bind80"]
```

```bash
docker build -t bind80 .
docker run --rm -p 8080:80 \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  --security-opt no-new-privileges:true \
  --read-only \
  --tmpfs /tmp \
  bind80

curl localhost:8080
# hello from a non-root process on port 80
```

Read that `docker run` as a sentence: start with **zero** capabilities, add back exactly one, forbid ever gaining more, and make the filesystem immutable. That is the shape every production container should have.

### Step-by-step trace

1. **`./bind80` as uid 1000 → EACCES.** `bind()` on port 80 hits the kernel check `port < ip_unprivileged_port_start && !capable(CAP_NET_BIND_SERVICE)`. Your effective set is empty. Denied at gate 2.
2. **`setcap cap_net_bind_service=+ep`** writes the `security.capability` extended attribute onto the *inode*. `+e` sets the effective bit, `+p` puts it in the file's permitted set. Confirm with `getfattr -n security.capability ./bind80`.
3. **`execve("./bind80")`** — the kernel runs the transformation formula. `F(permitted)` now contains `CAP_NET_BIND_SERVICE`, it is within your bounding set, so it lands in `P'(permitted)`. `F(effective)` is set, so `P'(effective) = P'(permitted)`.
4. **`bind()` re-runs the same check.** `capable(CAP_NET_BIND_SERVICE)` is now true. Allowed — while ruid, euid, and suid all remain 1000. No privilege was escalated; one specific power was delegated.
5. **`getpcaps <pid>`** reads `/proc/<pid>/status` and confirms exactly one capability, not a root shell.
6. **In the container**, `--cap-drop=ALL` clears the **bounding** set. This is the subtle and important part: bounding is a ceiling on what `execve` may add, so with an empty bounding set the file capability in step 3 would be filtered out and the bind would fail again. `--cap-add=NET_BIND_SERVICE` puts that one capability back into the bounding set, letting the file cap through. Drop and add are operating on the ceiling, not on the live set.
7. **`--read-only`** means even a full RCE in your handler cannot write a payload to disk. `/tmp` is a tmpfs, wiped on exit.

---

## Pitfalls

**1. Bind-mount uid mismatch**

**Symptom:** `-v ./data:/data` and the container gets `EACCES` writing, or creates files the host user cannot delete. `ls -l` inside shows a wrong or numeric owner.
**What happens:** Rootful Docker does not translate uids. Container uid 1000 *is* host uid 1000. If the image's app user is uid 1000 but your host directory is owned by host uid 501 (or by root from an earlier run), the integers do not match. The names shown on each side are separate fictions from separate `/etc/passwd` files.
**Fix:** Compare `ls -ln` on the host with `id` in the container and make the integers agree. Either `--user "$(id -u):$(id -g)"`, or `chown -R 1000:1000 ./data` on the host to match the image's user, or build the image with a uid matching your host user. On rootless Docker/Podman, add `--userns=keep-id` (Podman) so your host uid maps to itself.

---

**2. Running as root in the container because "the container is the boundary"**

**Symptom:** No `USER` line in the Dockerfile. Everything works. The argument is that the container isolates it anyway.
**What happens:** Container root is uid 0 on the host kernel — the same kernel, no user namespace by default. Every escape (a kernel LPE, a mounted docker socket, a `hostPath` volume, a `--privileged` sibling) escalates directly to host root rather than to an unprivileged user. You are relying on one boundary with a real history of CVEs, with no defense in depth behind it.
**Fix:** `USER 1000:1000` in the Dockerfile. `runAsNonRoot: true` in Kubernetes so the kubelet refuses to start a root image. `--cap-drop=ALL` and add back. Root-in-container is a bet that the boundary is perfect.

---

**3. `chmod 777` as the fix**

**Symptom:** Permission error → `chmod -R 777` → it works → it ships.
**What happens:** You granted write to every uid on the machine, including every other container and any compromised process. You also destroyed the evidence of what the correct identity *was*. Worse, it frequently does not fix the problem at all, because the denial came from SELinux or from a missing `x` on a parent directory — and now you have a permissive tree *and* the original bug.
**Fix:** Run the triage workflow to find the real gate. Then use group ownership plus a setgid directory (`chgrp appdata`, `chmod 2775`) so shared write is scoped to a named group and *persists* for newly created files.

---

**4. Capability vanishes across exec**

**Symptom:** You grant a capability to a shell or a wrapper, it exec's your program, and the program has nothing. `getpcaps` on the child is empty.
**What happens:** `execve` recomputes the sets from the **file's** attributes: `P'(permitted) = (P(inheritable) & F(inheritable)) | (F(permitted) & P(bounding)) | P'(ambient)`. A binary with no file caps contributes zero on both terms, and if your ambient set is empty the whole expression is zero. Inheritable alone does nothing — it only works *paired with* the file's inheritable bits. This is exactly the gap the ambient set was created to close.
**Fix:** Put the capability on the file (`setcap cap_net_bind_service=+ep ./bin`), or use the ambient set (`capsh --caps="cap_net_bind_service+eip" --addamb=cap_net_bind_service -- -c './bin'`). Note that no_new_privs blocks the file-cap route — so in a `no-new-privileges` container, ambient (or a runtime that sets it for you) is the only path.

---

**5. SELinux denials invisible in application logs**

**Symptom:** Node logs `EACCES: permission denied, open '/data/x'`. `ls -ln` is perfect. `id` is correct. Owner matches. It still fails. Only on RHEL/Fedora; works on your Ubuntu laptop.
**What happens:** Gate 1 passed and gate 3 denied. SELinux compared the process's domain label against the file's type label and refused. Your application never learns why — it gets an errno and nothing else. The reason went to the audit log, which your app cannot see.
**Fix:** `getenforce`, then `sudo ausearch -m AVC -ts recent`. For bind mounts, add `:z` (shared) or `:Z` (private) to relabel: `-v /host/data:/data:z`. Confirm the hypothesis with `setenforce 0` if you must, but never leave it there — and never let "disable SELinux" become the team's install instruction.

---

**6. setuid binaries and no-new-privs**

**Symptom:** You add `--security-opt no-new-privileges:true` and something inside the container breaks — `sudo` fails, `ping` stops working, an entrypoint that drops privileges errors out.
**What happens:** That flag is exactly a promise that `execve` grants nothing new. Setuid bits are ignored; file capabilities do not expand your permitted set. Anything that *relied* on gaining privilege at exec now cannot.
**Fix:** This is the flag working. Remove the dependency rather than the flag: drop `sudo` and `gosu` from the image and use `USER` directly, or set the needed capability ambiently at container start via the runtime. If a legacy entrypoint genuinely must drop privileges itself, prefer `--user` on the runtime so nothing has to drop anything.

---

**7. Treating the container as a VM**

**Symptom:** "It is isolated, so root inside is fine / we can skip the capability work / a compromise is contained."
**What happens:** A VM has a hypervisor and a *separate kernel*. A container is processes on **your kernel**, fenced by namespaces, cgroups, capabilities, seccomp, and an LSM. Every one of those is a software check in the same kernel the attacker is already talking to. The attack surface is the entire syscall interface. It is a real and useful boundary — it is not a hypervisor.
**Fix:** Assume the container might be escaped and make the escape land somewhere useless: non-root user, `--cap-drop=ALL`, `no-new-privileges`, read-only rootfs, default seccomp on. If you truly need VM-grade isolation for hostile code, that is gVisor or Kata Containers, not a tighter Dockerfile.

---

**8. `--privileged` as a debugging habit that ships**

**Symptom:** Something fails mysteriously, `--privileged` fixes it, the flag stays in the compose file forever.
**What happens:** It grants all capabilities, disables seccomp, disables the LSM, and unmasks `/proc` and `/sys` — turning off *three of the four gates at once*. It is not "a bit more permission"; it is opting out of the container security model wholesale, and container-escape write-ups almost always start there.
**Fix:** Use it as a bisection tool, then find the *one* thing you needed — nearly always a single capability (`--cap-add=SYS_PTRACE` for debuggers, `NET_ADMIN` for network tooling) or a single device (`--device=/dev/foo`). Add that. Delete the flag.

---

## Coming from Windows

You have every one of these concepts already. They are shaped differently, and one of the mappings is much closer than you would guess.

**SIDs vs integer uids.** Windows identifies principals with a **SID** — `S-1-5-21-<domain>-<rid>`, globally unique, carrying its issuing authority in the value itself. Two machines will never accidentally issue the same user SID. Linux uses a small integer, unique only within one `/etc/passwd`, and uid 1000 on your laptop is a completely different person from uid 1000 in your container image — and the kernel cannot tell. That collision is not a bug being tolerated; it is the direct cause of the volume-permission problem, and the reason `ls -ln` matters. Windows made identity global. Linux made it local and cheap, then had to bolt on user namespaces to map between realms.

**ACLs vs mode bits.** NTFS gives every object a **DACL** — an ordered list of ACEs, each granting or denying one of ~14 fine-grained rights (`FILE_WRITE_DATA` and `FILE_APPEND_DATA` are separate rights) to any SID, with inheritance flags. Plus a **SACL** for auditing, which Linux has no per-object equivalent to at all. Linux's classic mode bits give you three rights (rwx) for three principals (owner, group, other): nine bits. Windows is vastly more expressive per object; Linux is coarser but far more composable — nine bits are trivially readable at a glance, cheap to check, and easy to script over. POSIX ACLs (`setfacl`/`getfacl`) close some of the gap and are what you reach for when three principals genuinely is not enough. Note also that Windows evaluates deny-ACEs *before* allow-ACEs; Linux mode bits have no concept of an explicit deny, which is exactly why the "owner has fewer permissions than other" case is a Linux curiosity that surprises people.

**UAC token elevation vs setuid.** Both solve "an ordinary user needs to do a privileged thing." UAC splits your logon into two tokens — filtered and elevated — and elevating swaps which one your *new process* runs with, gated by a consent prompt on the secure desktop. Setuid instead attaches privilege to **the binary**: exec it and your euid becomes the file owner's, no prompt, no user interaction. UAC's trust anchor is the human clicking yes; setuid's trust anchor is the binary policing itself. That is why setuid has a long CVE history and why the modern direction is capabilities instead.

**Administrator vs root.** Closer than people say, in that both are conventionally-all-powerful. But the Windows Administrator token is explicitly *a list of privileges you can enumerate* (`whoami /priv`), while root was historically a single magic integer the kernel special-cased. Windows had the decomposed model first.

**And here is the one that should land: Windows privileges are Linux capabilities.** `SeDebugPrivilege` is `CAP_SYS_PTRACE` — attach to and read any process. `SeBackupPrivilege` / `SeRestorePrivilege` are `CAP_DAC_OVERRIDE` / `CAP_DAC_READ_SEARCH` — bypass the ACL/mode check entirely for backup purposes. `SeTakeOwnershipPrivilege` is `CAP_CHOWN`. `SeLoadDriverPrivilege` is `CAP_SYS_MODULE`. `SeImpersonatePrivilege` is roughly `CAP_SETUID`. The *design* is the same design: shatter the superuser into named, individually-grantable powers so a service can hold exactly the one it needs. Even the failure mode is shared — just as `SeDebugPrivilege` or `SeImpersonatePrivilege` is a well-known Windows privilege-escalation stepping stone, `CAP_SYS_ADMIN` and `CAP_SYS_PTRACE` are container-escape primitives. `whoami /priv` and `capsh --print` are the same command.

`CAP_SYS_ADMIN` deserves its own note, because it has no clean Windows analogue: it is a junk drawer. Mount, pivot_root, namespace creation, quota control, and dozens of unrelated operations all landed behind it because nobody wanted to define a new capability each time. Granting it is close enough to granting root that the kernel's own documentation advises avoiding it wherever possible. If a tool asks for `CAP_SYS_ADMIN`, treat that as "this wants root" and price it accordingly.

**One thing with no Windows analogue:** SELinux/AppArmor. Windows has no widely-deployed mandatory-access-control layer that runs orthogonally *after* the DACL check and can veto it. (Mandatory Integrity Control is the nearest cousin and is far narrower.) So the "the permissions are obviously correct and it is still denied" experience is genuinely new to you. It is gate 3. Reach for `getenforce` before you reach for confusion.

---

## Terms used

- **uid / gid** — Integers identifying a user and group to the kernel. The kernel compares only these. Names are userspace decoration.
- **real / effective / saved uid** — Who launched the process / who the kernel checks against / a parked value allowing privilege to be dropped and regained.
- **setuid bit** — Mode bit making a binary run with its *owner's* euid rather than the caller's. The historical mechanism behind `sudo`, and a persistent source of vulnerabilities. Contrast **setgid on a directory**, which causes files created inside to inherit the directory's group rather than the creator's primary group. The correct answer to shared-write, and the thing `chmod 777` is failing to do.
- **capability** — One of ~40 discrete slices of former root power, individually grantable to a process or attached to a file. A **file capability** is one stored in the `security.capability` xattr on an inode and applied at `execve`; set with `setcap`, read with `getcap`.
- **permitted / effective / inheritable / bounding / ambient** — The five capability sets: the ceiling / the live set / the exec-survivors that need the file's cooperation / the one-way ceiling on what exec may add / the exec-survivors that do not need file caps.
- **DAC vs MAC / LSM** — Discretionary Access Control is the classic uid/gid/mode-bit check ("discretionary" because the owner decides). Mandatory Access Control, via a Linux Security Module (SELinux, AppArmor), is a second label-based check ANDed with DAC and set by policy rather than by the file's owner.
- **AVC denial** — SELinux's "Access Vector Cache" denial record. The audit-log entry explaining a refusal your application only saw as EACCES. Find with `ausearch -m AVC`.
- **no_new_privs** — A one-way, inherited process flag promising that `execve` will never grant privileges you lacked. Disables setuid and file caps. Required for unprivileged seccomp.
- **seccomp-bpf** — Per-syscall filtering by number and argument. Docker applies a default profile blocking ~44 of 300+ syscalls to every container.
- **user namespace / `/etc/subuid`** — A uid/gid translation layer (uid 0 inside can be uid 1000 outside) and the per-user host uid ranges it may map into. The mechanism behind rootless containers, and why their files land on the host owned by uid 100999. Mechanics in L09.
- **PAM** — Pluggable Authentication Modules. The `/etc/pam.d/` stack deciding *how* authentication happens for `sudo`, `login`, and `sshd`.

---

## Going deeper

### Immediately relevant
- [capabilities(7)](https://man7.org/linux/man-pages/man7/capabilities.7.html) — The authoritative list of all ~40 capabilities and the exact `execve` transformation formula. Read the "Transformation of capabilities during execve()" section when a capability mysteriously disappears.
- [credentials(7)](https://man7.org/linux/man-pages/man7/credentials.7.html) — How real/effective/saved uids and supplementary groups actually work; the precise rules for when each may change. Pairs with [namei(1)](https://man7.org/linux/man-pages/man1/namei.1.html), which resolves a whole path and shows mode bits at every level — where the denial usually is.
- [no_new_privs kernel doc](https://www.kernel.org/doc/html/latest/userspace-api/no_new_privs.html) — Two pages, and it explains exactly why unprivileged seccomp requires the flag.
- [Docker seccomp profile](https://docs.docker.com/engine/security/seccomp/) — What the default profile blocks and how to write a narrower one instead of reaching for `unconfined`.
- [setcap(8)](https://man7.org/linux/man-pages/man8/setcap.8.html) and [capsh(1)](https://man7.org/linux/man-pages/man1/capsh.1.html) — The two tools from the artifact. `capsh --print` and `capsh --decode=` are your capability debuggers.

### Variations worth building
- Repeat the artifact with `net.ipv4.ip_unprivileged_port_start=80` instead of the capability, and diff the `getpcaps` output. Same outcome, zero privilege. See [ip_unprivileged_port_start](https://sysctl-explorer.net/net/ipv4/ip_unprivileged_port_start/) for the semantics, and note it is per-network-namespace.
- Reproduce the volume-permission bug deliberately: `docker run -v $PWD:/data --user 999 alpine touch /data/x`. Then fix it three ways — `--user $(id -u)`, host `chown`, and rootless `--userns=keep-id` — and inspect `ls -ln` after each. Nothing teaches the uid-mapping model faster.
- Take a real service you run, start it with `--cap-drop=ALL`, and add capabilities back one at a time until it works. The list you end up with is almost always shorter than you expected, and that exercise is the whole practice. Then write a 20-line libseccomp filter that blocks `execve` and try to spawn a shell from the process — that is gate 4 closing.

### Further reading
- [Rootless Docker](https://docs.docker.com/engine/security/rootless/) — The setup and, more usefully, the honest list of its limitations before you adopt it.
- [Kubernetes securityContext](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) — Where `runAsNonRoot`, `allowPrivilegeEscalation`, `capabilities.drop`, and `readOnlyRootFilesystem` actually live. See also `../../kubernetes/_index.md`.
- [user_namespaces(7)](https://man7.org/linux/man-pages/man7/user_namespaces.7.html) — The full uid-mapping mechanics. Skim now for the `/etc/subuid` model; L09 covers it properly.
- [Containers and low ports](https://raesene.github.io/blog/2021/07/03/containers-and-low-ports/) — Rory McCune on why binding :80 in a container works without the capability, which is the sysctl detail nearly every tutorial gets wrong.
- [Binding to low ports as non-root](https://nickjanetakis.com/blog/binding-to-low-ports-as-a-non-root-user-with-docker-and-kubernetes) — The practical Docker/Kubernetes comparison of the capability route versus the sysctl route.

### Bridge to L06

You now know how the kernel decides *whether* your process may touch a resource. L06 asks what happens once it does: **memory**. Virtual memory and why every process believes it owns the whole address space; the page cache and why your "RAM is full" panic is usually wrong; swap and why disabling it does not do what you think; and the OOM killer — the kernel's own permission decision, made against your process, at the worst possible moment. The container connection is direct: a memory cgroup limit is the reason your Node process dies at exactly 512MB with no stack trace, and the reason `kubectl describe pod` says `OOMKilled` while your APM shows plenty of headroom.
