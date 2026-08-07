# The Unix Model and the Kernel Boundary

> **There is exactly one door**: every effect your program has on the outside world is a syscall through a hardware-enforced boundary, and once you can see that door you can debug things that otherwise look like magic.

**Tier:** Beginner  ·  **Lesson handle:** Run `strace` on a misbehaving process and read the syscall trace to find where it actually failed, instead of guessing from a stack trace.

---

## Intuition

Think about a bank teller window from the 1970s — the kind with thick glass and a small drawer at the bottom. You are on the customer side. The money, the ledgers, the vault, and the authority to move any of it are on the other side. You cannot reach through the glass. You cannot lean over and grab a stack of bills. The *only* way anything moves is that you write your request on a slip, put it in the drawer, and push. The teller reads the slip, decides whether you are allowed, does the thing, and pushes a receipt back.

That is the kernel boundary, and the glass is enforced by the CPU, not by convention. Your process runs in user mode, where a whole category of instructions simply does not work — you cannot touch a disk controller, you cannot map arbitrary physical memory, you cannot read another process's pages. The kernel runs in a privileged mode where it can do all of that. The slip in the drawer is a syscall. Everything your program does that leaves its own address space — opening a file, sending a packet, allocating memory from the OS, forking, printing a line — is a slip through that drawer. There is no back door. There is no "just this once."

Now the part that makes Unix specific rather than generic. Most operating systems give the teller a hundred different windows: one for files, one for network, one for devices, one for pipes, one for the registry. Unix made a bet that almost everything could be a *slip of the same shape*. You get back a small integer — a file descriptor — and then `read`, `write`, and `close` work on it. A file on disk. A TCP connection. A terminal. A pipe to another process. A hardware device in `/dev`. A kernel data structure exposed as text under `/proc`. The uniformity is the point: `cat`, `grep`, and every shell redirection you have ever written work on all of those without knowing what any of them are, because they all speak the same three verbs.

That bet is genuinely powerful and genuinely leaky, and being honest about the leak is more useful than repeating the slogan. You cannot `open("/tcp/1.2.3.4/443")`. To get a socket fd you must call `socket()`, then `bind()` or `connect()` — verbs that exist *only* for sockets. Once you have the fd, `read`/`write` mostly work, but "mostly" is doing real work in that sentence: you cannot `lseek` a socket, and `write` on a socket can partially succeed in ways a regular file write will not. Plan 9 later went further and made the network actually be a filesystem; Linux did not. So "everything is a file" is best read as "everything is a file *descriptor*, and the descriptor is a uniform handle over a decidedly non-uniform set of things."

Here is why you should care, coming from where you are coming from. You develop on Windows and deploy into containers. A container is not a VM — it is a normal process on the host, hitting the *host's* kernel through this exact same door. Your Alpine image ships a different C library than your Debian image, but both of them are just different sets of slips going through the same window to the same teller. Almost every strange container failure you will ever hit — "works on my machine, segfaults in prod", "GLIBC_2.34 not found", "DNS resolves differently in Alpine" — lives in the thin layer between your code and that door. This lesson is about learning to see the door.

---

## What's actually happening

### The two modes and the transition

x86-64 CPUs have privilege rings. Linux uses exactly two of them: ring 3 for userspace, ring 0 for the kernel. Ring 3 code physically cannot execute privileged instructions or touch kernel memory — the MMU and the CPU's privilege checks enforce it, and violations raise a fault rather than politely failing.

There are exactly three ways to leave ring 3:

1. **A syscall** — you asked. Voluntary.
2. **An interrupt** — hardware wanted attention (timer, NIC, disk). Involuntary, unrelated to what you were doing.
3. **A fault/exception** — you did something that needs the kernel's help or judgment (page fault, divide by zero, illegal instruction). Involuntary, and caused by you.

A page fault is worth pausing on, because it is the reason "memory access" and "I/O" are not as different as they look. When you touch a page that is mapped but not resident, the CPU traps to ring 0, the kernel goes and gets it (maybe from disk, maybe zero-fills it), and returns — and your instruction re-executes as if nothing happened. Your code did not call anything. The kernel ran anyway. This is why `mmap`-ing a file and reading it "without syscalls" is a half-truth: you traded explicit `read` calls for implicit page faults.

```
        USERSPACE (ring 3)                    KERNEL (ring 0)
  ┌───────────────────────────────┐
  │  your C# / Node / Go code     │
  │            │                  │
  │            ▼                  │
  │  libc: write(fd, buf, n)      │
  │    - set rax = 1              │
  │    - rdi=fd rsi=buf rdx=n     │
  │    - SYSCALL  ────────────────┼──── ring transition ────┐
  │                               │   (CPU: swap stacks,    │
  │                               │    save rip→rcx,        │       ┌──────────────────┐
  │                               │    rflags→r11)          └──────▶│ entry_SYSCALL_64 │
  │                               │                                 └────────┬─────────┘
  │                               │                                          ▼
  │                               │                                 sys_call_table[rax]
  │                               │                                          ▼
  │                               │                                    ksys_write()
  │                               │                                          ▼
  │                               │                                 VFS → filesystem/socket
  │                               │                                          ▼
  │   rax = 42  (bytes written)   │◀─── SYSRET ──────────────────  rax = 42, or -EBADF (-9)
  │   OR                          │
  │   rax = -9  → libc sets       │
  │     errno=EBADF, returns -1   │
  └───────────────────────────────┘

  ── vDSO fast path (no ring transition at all) ──
  │  clock_gettime() ──▶ __vdso_clock_gettime ──▶ reads a kernel-maintained
  │                       (a real function call)   page mapped read-only
  │                                                into YOUR address space
  └────────────────────────────────────────────────────────────────────────
```

### What a syscall literally is

On x86-64 Linux, per [`syscall(2)`](https://www.man7.org/linux/man-pages/man2/syscall.2.html), the convention is:

| Slot | Register |
|---|---|
| syscall number | `rax` |
| arg 1 | `rdi` |
| arg 2 | `rsi` |
| arg 3 | `rdx` |
| arg 4 | `r10` (**not** `rcx`) |
| arg 5 | `r8` |
| arg 6 | `r9` |
| return value | `rax` |

Then you execute one instruction: `syscall`.

Two details that trip people up. First, arg 4 is `r10`, not `rcx`, even though the normal C function ABI uses `rcx` — because the `syscall` instruction itself clobbers `rcx` (it stashes the return address there) and `r11` (it stashes `rflags`). The syscall ABI and the C ABI are *deliberately different*, which is exactly why a wrapper has to exist. Second, there are only six argument registers, which is why syscalls with more inputs (`mmap`, historically `clone`) take a struct pointer instead.

The syscall number is not a name. It is an index into `sys_call_table`, and **the numbers differ per architecture**. `write` is 1 on x86-64 and 64 on arm64. Never hardcode them; use `SYS_write` from `<sys/syscall.h>`. Verify the current table for your arch at `/usr/include/asm/unistd_64.h` or in `syscalls(2)`.

### The negative errno convention (the part people get wrong)

The **kernel** does not have an `errno`. It returns a single signed value in `rax`. On failure it returns a small negative number in the range `-1` to roughly `-4095` — the negated errno. `-9` means `EBADF`. `-2` means `ENOENT`.

**libc** is what turns that into the C convention you know: if the return is in the error range, libc negates it, stores it in `errno`, and returns `-1`.

This matters concretely: if you make a raw syscall via inline asm or via Go's `syscall` package internals, **`errno` is not set** — you get the negative value directly and must interpret it yourself. It also explains an apparent absurdity: `lseek` can legitimately return a huge value that looks negative-ish, and `mmap` returns a pointer that could theoretically collide with the error range. The kernel reserves the top `-4095..-1` window specifically so those cases stay unambiguous.

`errno` itself is **thread-local** (it is a macro expanding to something like `*__errno_location()`). It is only meaningful immediately after a failed call. Anything in between — including a logging call, including a `printf` — can and will clobber it.

### libc is a library, not the OS

This is the single most important mental correction for someone coming from Windows.

On Linux, **the kernel syscall interface is the stable ABI**. libc is just a userspace library that wraps it. You can write a working Linux binary with zero libc — Go famously does exactly this for most syscalls on Linux, statically emitting `syscall` instructions itself. glibc, musl, bionic, and dietlibc are alternative implementations of the same wrapping job.

So when you swap `mcr.microsoft.com/dotnet/aspnet:9.0` for `mcr.microsoft.com/dotnet/aspnet:9.0-alpine`, you are not changing kernels. You are changing *which library sits between your code and an unchanged kernel*. Everything below the door is identical. Everything in that thin layer is up for grabs.

### glibc vs musl — the real production trap

Per the [musl wiki's own list of functional differences](https://wiki.musl-libc.org/functional-differences-from-glibc.html), these are not cosmetic:

- **Default thread stack size.** musl defaults to 128 KB (80 KB before 1.1.21). glibc derives it from `RLIMIT_STACK`, typically 2–8 MB. A deeply recursive parser that is fine on Debian segfaults on Alpine. musl chose the small default on purpose: it targets systems with resource limits and no overcommit, where 8 MB per thread wrecks accounting. Since musl 1.1.21 you can raise it at link time with `-Wl,-z,stack-size=N`, or per-thread with `pthread_attr_setstacksize`.
- **DNS resolution.** musl queries all nameservers in `resolv.conf` **in parallel** and takes the first response; glibc tries them **sequentially**. musl also handles `search` domains differently — it will not fall back through search the way glibc does. In Kubernetes, where `resolv.conf` is generated with `ndots:5` and a search list, this is a real behavior change, not a theoretical one. See [`../../kubernetes/_index.md`](../../kubernetes/_index.md) for the cluster-DNS side of that story.
- **`dlclose` is a no-op.** musl loads shared libraries permanently for the process lifetime. glibc refcounts and unloads. If you rely on destructors running or static storage resetting on unload, musl silently will not do it.
- **No `LD_PRELOAD`-shaped NSS.** glibc's Name Service Switch plugin architecture does not exist in musl. If something in your stack expects `nsswitch.conf` to work, it will not.

For .NET specifically: Alpine needs the `linux-musl-x64` / `linux-musl-arm64` RID, which are real, documented RIDs in the [RID catalog](https://learn.microsoft.com/en-us/dotnet/core/rid-catalog). Note that as of .NET 8+ the SDK uses a smaller *portable* RID graph and no longer resolves distro-specific RIDs by default — so a NuGet package shipping a native `.so` built against glibc will restore fine and then fail to load at runtime on Alpine. That failure surfaces as a `DllNotFoundException` at first use, not at build. Same class of problem for Node: any package with a prebuilt native addon (`node-gyp`, `sharp`, `better-sqlite3`) may have no musl prebuild and will either compile from source in your image or fall over.

### Symbol versioning: why "GLIBC_2.34 not found" happens

glibc uses ELF **symbol versioning**. A single `libc.so.6` exports several versions of the same symbol name, tagged like `memcpy@GLIBC_2.2.5` and `memcpy@GLIBC_2.14`. When you link, the linker records the *highest* version it saw. That binary then requires a glibc at least that new.

This is why glibc is **backward compatible but not forward compatible**: a binary built on glibc 2.31 runs on 2.36; a binary built on 2.36 does not run on 2.31. It fails at load time with `version 'GLIBC_2.34' not found`. This is the classic multi-stage Dockerfile bug — build stage on a newer base, runtime stage on an older slim base.

Two things to internalize. First, symlinking a newer libc over an older one does not fix it; the version tags are structural, and you will get crashes rather than a clean error. The fix is to **build against the oldest glibc you intend to deploy to**, i.e. make your build image's glibc ≤ your runtime image's. Second, and this is the honest asymmetry worth staring at:

> Linus's rule — "we do not break userspace" — makes the **kernel** ABI effectively permanent. The kernel documents a backward-compatibility guarantee of *at least* two years for stable interfaces, and in practice syscalls are never removed. A statically linked binary from 2005 still runs on a 2026 kernel. But glibc is **userspace**, and that promise does not cover it. Nearly every "Linux binary compatibility" complaint you have ever heard is not about the kernel at all — it is about glibc symbol versioning.

### vDSO: the syscall that isn't

Ring transitions are cheap now (tens to low-hundreds of nanoseconds) but not free, and Meltdown/Spectre mitigations (KPTI) made them meaningfully worse. For a handful of calls that get hammered — clocks especially — that overhead is the whole cost.

The kernel's answer is the **vDSO** (virtual dynamic shared object): a small shared library the kernel maps into *every* process's address space at exec time. Per [`vdso(7)`](https://man7.org/linux/man-pages/man7/vdso.7.html), x86-64 exports `__vdso_clock_gettime`, `__vdso_gettimeofday`, `__vdso_time`, and `__vdso_getcpu`.

The kernel keeps a page of timekeeping data updated and maps it read-only into your process. `__vdso_clock_gettime` is *ordinary userspace code* that reads that page and does arithmetic. No `syscall` instruction. No ring transition. libc resolves the vDSO symbol at startup and routes `clock_gettime` there transparently.

This is why `DateTime.UtcNow` in a hot loop is not a syscall storm, and it is why `strace` on a timestamp-heavy program shows suspiciously few clock calls — **strace cannot see the vDSO, because nothing crosses the boundary to trace**. That is not strace lying; it is the boundary genuinely not being crossed.

Caveat worth knowing: the fast path depends on the clocksource. If your machine falls back to a clocksource the vDSO cannot handle (some virtualized environments end up on `xen` or `acpi_pm` rather than `tsc`), `clock_gettime` silently degrades to a real syscall and gets ~10–50x slower. Check with:

```bash
cat /sys/devices/system/clocksource/clocksource0/current_clocksource
```

### Static vs dynamic linking

| | Dynamic | Static |
|---|---|---|
| libc resolution | at load, via `ld.so` | baked in |
| Needs matching glibc on host | yes | no |
| Image size | smaller | larger |
| Security patch to libc | rebuild base image | rebuild **your** binary |
| glibc + `getaddrinfo`/NSS | works | **partially broken** |

That last row is the trap. Statically linking glibc "works" until you call `getaddrinfo` or `getpwnam`, because NSS `dlopen`s plugins at runtime — which a static binary cannot reliably do. glibc will warn at link time and then fail at runtime in prod. musl has no such problem: fully static musl binaries are genuinely self-contained, which is exactly why Rust's `x86_64-unknown-linux-musl` target and Go's default static builds are the standard recipe for `FROM scratch` images. See [`../../docker/_index.md`](../../docker/_index.md) for the image-layering side.

Check any binary:

```bash
file ./myapp                 # "dynamically linked" vs "statically linked"
ldd ./myapp                  # lists .so deps; "not a dynamic executable" = static
objdump -T /lib/x86_64-linux-gnu/libc.so.6 | grep memcpy   # see version tags
```

---

## The workflow (copy this)

1. **Establish what the binary needs before you ship it.** `file ./app` for static/dynamic, `ldd ./app` for shared deps. If any `=> not found` appears, you have a runtime failure waiting.
2. **Find the glibc floor your binary demands.** `objdump -T ./app | grep -o 'GLIBC_[0-9.]*' | sort -uV | tail -1`. That is the minimum glibc your runtime image must have. Compare against `ldd --version` in the runtime image, not the build image.
3. **Reproduce the failure under `strace`, not under a debugger.** `strace -f -o trace.log ./app`. Use `-f` always — you almost certainly have threads or children, and without it you will trace the wrong task and conclude nothing happened.
4. **Filter to the boundary you suspect.** `strace -f -e trace=openat,connect,stat ./app` for "can't find the file / can't reach the service" bugs. `-e trace=%network`, `-e trace=%file`, and `-e trace=%memory` are the shorthand classes.
5. **Read the trace backwards from the death.** The last few syscalls before the failure are the actual story. Look for the first call returning `-1 ENOENT` / `-1 ECONNREFUSED` / `-1 EACCES`. The errno is the answer; the stack trace was the guess.
6. **Distinguish "no syscall" from "failed syscall".** If the trace shows the call was never made, the bug is above the boundary — in your code, your config, your DI container. If the call was made and returned an errno, the bug is below — permissions, paths, network, kernel policy. This single fork saves hours.
7. **When strace shows nothing at all, suspect the vDSO or a cache.** Time calls and (on newer kernels) some `getrandom` paths do not cross the boundary. Absence of a syscall is evidence, not a dead end.
8. **Confirm your fix at the boundary, not in the logs.** Re-run the same filtered strace and verify the specific call now returns success. Logs can lie about what was attempted; the syscall trace cannot.

---

## Produce the artifact

A single program that performs the *same operation* two ways — through libc, and via a raw syscall — so you can watch the boundary behave identically while `errno` does not.

```c
// boundary.c — build: gcc -O0 -o boundary boundary.c
#define _GNU_SOURCE
#include <unistd.h>
#include <sys/syscall.h>
#include <errno.h>
#include <string.h>
#include <stdio.h>
#include <inttypes.h>
#include <time.h>

// Raw x86-64 syscall. Deliberately bypasses libc's errno handling
// so we can see the kernel's actual negative-errno return value.
static long raw_syscall3(long nr, long a1, long a2, long a3) {
    long ret;
    __asm__ volatile (
        "syscall"
        : "=a" (ret)
        : "a" (nr), "D" (a1), "S" (a2), "d" (a3)
        : "rcx", "r11", "memory"   // syscall clobbers rcx and r11
    );
    return ret;
}

int main(void) {
    const char *ok  = "path A: libc write\n";
    const char *ok2 = "path B: raw syscall write\n";

    // --- Path A: libc wrapper. Sets errno, returns -1 on failure.
    ssize_t a = write(1, ok, strlen(ok));
    fprintf(stderr, "libc write   -> ret=%zd errno=%d (%s)\n",
            a, errno, a < 0 ? strerror(errno) : "no error");

    // --- Path B: raw. Same kernel work, no errno bookkeeping.
    long b = raw_syscall3(SYS_write, 1, (long)ok2, (long)strlen(ok2));
    fprintf(stderr, "raw  write   -> ret=%ld\n", b);

    // --- Now the interesting half: force a failure both ways. fd 999 is closed.
    errno = 0;
    ssize_t c = write(999, "x", 1);
    fprintf(stderr, "libc write(999) -> ret=%zd errno=%d (%s)\n",
            c, errno, strerror(errno));

    errno = 0;
    long d = raw_syscall3(SYS_write, 999, (long)"x", 1);
    fprintf(stderr, "raw  write(999) -> ret=%ld errno=%d  <-- kernel gave us -EBADF directly\n",
            d, errno);

    // --- And the call that ISN'T a syscall at all.
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);   // resolves through the vDSO
    fprintf(stderr, "clock_gettime -> %" PRId64 ".%09ld (look for this in strace)\n",
            (int64_t)ts.tv_sec, ts.tv_nsec);
    return 0;
}
```

Run it under strace, tracing only what we care about:

```bash
gcc -O0 -o boundary boundary.c
strace -f -e trace=write,clock_gettime ./boundary
```

Representative output (your fd numbers and timings will differ):

```
write(1, "path A: libc write\n", 19)    = 19
write(2, "libc write   -> ret=19 errno=0 (no error)\n", 42) = 42
write(1, "path B: raw syscall write\n", 26) = 26
write(2, "raw  write   -> ret=26\n", 23) = 23
write(999, "x", 1)                      = -1 EBADF (Bad file descriptor)
write(2, "libc write(999) -> ret=-1 errno=9 (Bad file descriptor)\n", 56) = 56
write(999, "x", 1)                      = -1 EBADF (Bad file descriptor)
write(2, "raw  write(999) -> ret=-9 errno=0  <-- kernel gave us -EBADF directly\n", 70) = 70
write(2, "clock_gettime -> 918273.045881200 (look for this in strace)\n", 60) = 60
+++ exited with 0 +++
```

### Step-by-step trace

**1 — The two `write(1, ...)` calls are indistinguishable to strace.** One went through glibc's wrapper; one was four lines of inline asm. strace sees identical entries because strace watches the *boundary*, and at the boundary they are the same event. This is the proof that libc is not privileged — it is just a library that happens to know the calling convention.

**2 — strace prints `= -1 EBADF` for both failures.** Note that strace is *editorializing*. The kernel returned `-9` in `rax` in both cases. strace applies the libc convention when rendering. Your program saw two different things.

**3 — `libc write(999)` gave `ret=-1, errno=9`.** The wrapper saw `rax` in the error range, negated it into `errno`, and returned the sentinel `-1`. This is the entire job of the wrapper layer, visible in one line.

**4 — `raw write(999)` gave `ret=-9, errno=0`.** The kernel handed us `-EBADF` directly. `errno` stayed 0 because nothing set it — we skipped the only code that would have. If you take one thing from this artifact, take this: **`errno` is a userspace convention, not a kernel feature.** Any code doing raw syscalls (Go's runtime, a hand-rolled seccomp shim, an inline-asm hot path) that then reads `errno` is reading garbage from an unrelated earlier call.

**5 — `clock_gettime` never appears in the trace, despite `-e trace=clock_gettime` explicitly asking for it.** The line printed. The value is real and correct. But no syscall was made — libc resolved it to `__vdso_clock_gettime`, which read a kernel-maintained page already mapped into our address space and did arithmetic. Nothing crossed the boundary, so there was nothing to trace. On a VM whose clocksource is not `tsc`, re-run this and the line *will* appear — that is you watching the vDSO fast path fail closed into a real syscall.

**6 — Everything before `main` is invisible here because we filtered.** Drop `-e trace=` and re-run: you will see `execve`, then a long parade of `openat`/`mmap`/`mprotect` as `ld.so` locates and maps `libc.so.6`. That prologue *is* dynamic linking, happening at the boundary, before your first line runs. It is also exactly where `GLIBC_2.34 not found` dies — which is why that error appears before any of your logging.

---

## Pitfalls

**1. Building on a newer glibc than you deploy to**

**Symptom:** `./app: /lib/x86_64-linux-gnu/libc.so.6: version 'GLIBC_2.34' not found (required by ./app)`. Never reaches `main`. No application logs.

**What happens:** Your multi-stage Dockerfile builds on a base with glibc 2.36 and copies the artifact into a runtime base with 2.31. The linker recorded a requirement for the newest symbol version it saw. glibc is backward compatible, never forward compatible.

**Fix:** Make build-image glibc ≤ runtime-image glibc — usually by pinning both to the same distro release. Verify with `ldd --version` in *both* stages, and gate it in CI: `objdump -T ./app | grep -o 'GLIBC_[0-9.]*' | sort -uV | tail -1`. Symlinking a newer libc in is not a fix; it segfaults instead of erroring cleanly.

---

**2. Treating Alpine as "just a smaller Debian"**

**Symptom:** Image builds. Container starts. Then `DllNotFoundException`, or a native Node addon throws `Error: Could not load ... invalid ELF header`, or a Python wheel imports and immediately segfaults.

**What happens:** Alpine ships musl, not glibc. A native `.so` compiled against glibc will not load. For .NET, the RID must be `linux-musl-x64` / `linux-musl-arm64`; since .NET 8 the SDK uses a portable RID graph and no longer resolves distro-specific RIDs, so a glibc-only native NuGet asset restores *successfully* and fails at first use — build-green, runtime-red.

**Fix:** Set the RID explicitly and use the `-alpine` .NET base tags. For Node, confirm your native deps publish musl prebuilds (many do not) or accept a compile-from-source step. If you cannot verify every native dep, use `-slim`/Debian; Alpine's size win is not worth an unbounded audit.

---

**3. Recursive or deep-stack code segfaulting only on Alpine**

**Symptom:** Works everywhere; segfaults in the Alpine image, usually under load, usually in a parser or serializer. No exception, no stack trace — just SIGSEGV.

**What happens:** musl's default thread stack is 128 KB (80 KB pre-1.1.21). glibc gives 2–8 MB from `RLIMIT_STACK`. Your recursion depth was always fine at 8 MB. It is not fine at 128 KB. Runtimes that spawn their own threads (the .NET thread pool, libuv) inherit the small default unless they set it explicitly.

**Fix:** Raise it at link time with `-Wl,-z,stack-size=1048576` (musl ≥ 1.1.21), or per-thread via `pthread_attr_setstacksize`. Better: bound the recursion. If you cannot change either, this is a real reason not to use Alpine.

---

**4. Reading `errno` after anything at all**

**Symptom:** Error handling reports a plausible but completely wrong cause — `ENOENT` on a network timeout, `Success` on a hard failure.

**What happens:** `errno` is thread-local, only valid immediately after a failed call, and *never cleared on success*. Any intervening call — a log line, a `printf`, a `strerror`, an allocation — can set it. And raw syscalls do not set it at all.

**Fix:** Capture it into a local on the line after the failing call, before anything else runs: `int saved = errno;`. If you make raw syscalls, interpret the negative return value yourself and never consult `errno`.

---

**5. Running `strace` without `-f` and concluding the process "isn't doing anything"**

**Symptom:** You attach to your server, it is visibly serving traffic, and the trace shows a bare `epoll_wait` loop or nothing.

**What happens:** Without `-f`, strace follows only the initial thread. Your .NET or Node process does its real work on pool threads. You traced the supervisor and watched it wait.

**Fix:** Always `strace -f`. To attach to something running: `strace -f -p <pid>`. If attach fails with `Operation not permitted` in a container, you need `--cap-add=SYS_PTRACE` (or the host's `ptrace_scope` relaxed) — and note the default Docker seccomp profile blocks `ptrace` on older versions.

---

**6. Assuming the container has its own kernel**

**Symptom:** A container that needs a specific kernel feature — a syscall, an `io_uring` op, an fs feature, a `sysctl` — works on your CI host and fails in prod. Or an `arm64` image mysteriously fails on `amd64` under emulation.

**What happens:** A container is a process on the host, using the *host's* kernel. The image supplies userspace only. Your Ubuntu 24.04 image on a CentOS 7 host is running a 3.10 kernel, whatever the image's `/etc/os-release` claims. `uname -r` inside the container reports the **host's** kernel, and that is not a bug.

**Fix:** Treat the host kernel version as a real deployment constraint. Check `uname -r` on the actual nodes. Node-pool kernel skew in a Kubernetes cluster is a genuine source of "only fails on some pods" — see [`../../kubernetes/_index.md`](../../kubernetes/_index.md).

---

**7. Statically linking glibc and then resolving a hostname**

**Symptom:** A `FROM scratch` image works for everything except DNS. `getaddrinfo` fails or returns nothing. You may have ignored a link-time warning about `getaddrinfo` requiring shared libraries at runtime.

**What happens:** glibc's NSS `dlopen`s plugins (`libnss_dns.so`, `libnss_files.so`) at runtime. A static binary has no working dynamic loader, so lookups fail — but only for the NSS-backed calls, which is why everything else looks fine.

**Fix:** Do not statically link glibc if you need name resolution. Use musl instead (`x86_64-unknown-linux-musl` for Rust; Go's pure-Go resolver via `CGO_ENABLED=0`) — musl has no NSS and static musl binaries genuinely are self-contained.

---

**8. Blaming the kernel for a libc problem**

**Symptom:** "Linux binary compatibility is a mess" — a binary from one distro will not run on another, and the conclusion is that the kernel ABI is unstable.

**What happens:** Backwards. The kernel's userspace ABI is one of the most aggressively stable interfaces in computing — the documented guarantee is *at least* two years for stable interfaces, and in practice syscalls are effectively never removed. Every one of these failures is glibc symbol versioning, an NSS plugin, or a missing `.so` — all strictly userspace.

**Fix:** Fix it where it lives. Pin the build glibc, statically link with musl, or ship the deps. Do not go hunting for a kernel version to blame; check `objdump -T` and `ldd` first.

---

## Coming from Windows

| | Windows/NT | Linux |
|---|---|---|
| **Stable ABI boundary** | Win32 (`kernel32.dll`, `ntdll.dll`) | the **syscall interface itself** |
| **Raw syscall numbers** | private, undocumented, **change between builds** | public, documented, permanent per-arch |
| **Handle type** | `HANDLE` — opaque, kernel-object-typed | `int` fd — small index into a per-process table |
| **Process creation** | `CreateProcess` — one atomic call | `fork()` + `exec()` — two calls, and the gap is the point |
| **Shared-lib versioning** | side-by-side assemblies, WinSxS, the GAC | ELF soname + symbol versioning |
| **"The C library"** | MSVCRT/UCRT — an OS component | glibc/musl — a swappable library |

**The biggest inversion is where the stability promise lives.** On Windows, `ntdll.dll` *is* the syscall wrapper and Microsoft treats it as private implementation detail — NT syscall numbers genuinely shuffle between Windows builds, which is why the documented boundary is Win32, a userspace DLL. Your Windows binary depends on `kernel32.dll` existing, and Microsoft guarantees `kernel32.dll`.

Linux inverts this completely. The syscall numbers *are* the contract, Linus enforces "we do not break userspace" on that contract with legendary aggression, and glibc is explicitly not part of the promise. This is why Go can skip libc on Linux and simply cannot on Windows — there is no stable Windows syscall boundary to target, so Go on Windows links `kernel32.dll` like everyone else. And it is why "Linux breaks binary compatibility" is really "userspace libraries break compatibility while the kernel does not."

**Handles vs file descriptors is a smaller difference than it looks, but the small part bites.** Both are opaque per-process tokens for kernel objects. But an fd is a *small integer index*, and it is the lowest available one. That is not an implementation detail you can ignore — it is load-bearing. The reason `2>&1` works, the reason `command < file` works, is that the shell can `close(0)` and then `open(...)` and *know* it lands on 0. There is no Win32 equivalent because handles are opaque values you cannot predict. Fd numbering is a deliberate, exploited property.

**No `fork` is the one that reshapes your mental model.** `CreateProcess` builds a new process from scratch. `fork()` duplicates the caller — same memory (copy-on-write), same fds, same everything — and returns 0 in the child, the child's pid in the parent. The child then usually calls `exec()` to replace its image. The gap between them looks wasteful and is actually the design: it is where you close fds, redirect stdio, drop privileges, and set the process group — all with ordinary code, using the parent's own already-set-up state, before the new program exists. Every Unix shell feature you take for granted lives in that gap. Windows crams the equivalent into `STARTUPINFO` structs and a wall of flags.

**DLL hell has a real analogue, and it is meaner.** `.so` files carry a **soname** (`libfoo.so.1`) that encodes the ABI generation; incompatible versions coexist because they have different sonames. That much is cleaner than DLL hell. But glibc layers *symbol versioning* on top — one `libc.so.6` exporting `memcpy@GLIBC_2.2.5` alongside `memcpy@GLIBC_2.14`. The good news: glibc essentially never breaks old binaries. The bad news: you cannot go the other way, and the error arrives at load time in prod with no stack trace and none of your logging.

**One thing that will feel familiar:** WSL2 runs a real Linux kernel in a VM, so everything in this lesson is directly observable from your Windows box — `strace` included. Everything you learn here applies unchanged to your Docker deploys, because the container is using the host's kernel through this exact boundary. See [`../../docker/_index.md`](../../docker/_index.md).

---

## Terms used

**System call (syscall)**
The mechanism by which userspace requests a service from the kernel. On x86-64 Linux it is literally the `syscall` instruction, with the call number in `rax` and up to six arguments in `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9`.

**User mode / kernel mode (ring 3 / ring 0)**
The CPU privilege levels Linux uses. Ring 3 cannot execute privileged instructions or access kernel memory; the hardware enforces this. Ring 0 can do anything. Only a syscall, an interrupt, or a fault moves you between them.

**File descriptor (fd)**
A small non-negative integer indexing a per-process table of open kernel objects. The lowest free number is always assigned — a property shells depend on for redirection. The uniform handle that makes "everything is a file" work in practice.

**errno**
A thread-local userspace variable set by libc wrappers when a syscall fails. The kernel does not have one; it returns a small negative value (`-1` to `-4095`) that libc negates into `errno` before returning `-1`. Only valid immediately after a failed call.

**libc**
The C standard library — an ordinary userspace library that wraps syscalls in C-callable functions. glibc, musl, and bionic are different implementations. Not part of the kernel and not covered by the kernel's stability promise.

**glibc**
The GNU C Library. The default on Debian, Ubuntu, RHEL, and most distros. Feature-rich, backward compatible via symbol versioning, and never forward compatible.

**musl**
A small, MIT-licensed libc used by Alpine Linux. Correct and standards-compliant, but differs from glibc in defaults that matter in production: 128 KB thread stacks, parallel DNS, no-op `dlclose`, no NSS. Statically links cleanly, which glibc does not.

**Symbol versioning**
An ELF mechanism letting one shared library export multiple versions of a symbol name (`memcpy@GLIBC_2.14`). Binaries record the highest version they linked against, producing the `version 'GLIBC_2.34' not found` failure when run against an older glibc.

**soname**
The ABI-generation name embedded in a shared library (`libfoo.so.1`). Programs link against the soname, not the filename, so incompatible major versions can be installed simultaneously.

**vDSO (virtual dynamic shared object)**
A small shared library the kernel maps into every process's address space, exporting `__vdso_clock_gettime`, `__vdso_gettimeofday`, `__vdso_time`, and `__vdso_getcpu` on x86-64. These read a kernel-maintained page directly, so they cost no ring transition and are invisible to `strace`.

**strace**
A tool using `ptrace(2)` to intercept and print every syscall a process makes, with decoded arguments and return values. The direct way to observe the kernel boundary. Slows the traced process substantially — a diagnostic tool, not a profiler.

**ioctl**
The escape hatch. `ioctl(fd, request, argp)` is a catch-all syscall for device-specific operations that do not fit `read`/`write` — terminal size, network interface flags, and thousands of driver-specific commands. Its existence is the honest admission that the file abstraction does not actually cover everything.

**/proc and /sys**
Virtual filesystems exposing kernel state as readable and writable text. `/proc` covers process and system info (`/proc/self/status`, `/proc/meminfo`); `/sys` exposes the device model and tunables. They are the file abstraction applied to things that are not files at all — and how tools like `top` and `ps` actually work.

**RID (Runtime Identifier)**
.NET's platform target string. `linux-x64` means glibc; `linux-musl-x64` means Alpine. Since .NET 8 the SDK uses a portable RID graph and no longer resolves distro-specific RIDs, which is why a glibc-only native asset can restore cleanly and fail at runtime.

**Kernel ABI stability**
Linux's guarantee that a working userspace program keeps working across kernel upgrades — "we do not break userspace." Documented as *at least* two years for stable interfaces; in practice syscalls are never removed. Notably does **not** extend to glibc.

---

## Going deeper

### Immediately relevant

- Run `strace -f -c ./yourapp` on something you actually ship. The `-c` flag gives a syscall histogram — count, time, errors. The top row is usually the surprise.
- Run `objdump -T` on every native `.so` your project ships and record the maximum `GLIBC_` version. Put that check in CI. It is three lines and it prevents pitfall #1 permanently.
- `cat /proc/self/maps` and find the `[vdso]` and `[vvar]` regions — the fast path, mapped into your own address space, visible as text. Then check the clocksource on your prod hosts (`/sys/devices/system/clocksource/clocksource0/current_clocksource`); if it is not `tsc`, your timestamp calls are real syscalls.
- `ldd $(which node)` and `ldd` your .NET host on both a Debian and an Alpine image side by side. The diff *is* the lesson.

### Variations worth building

1. Port the artifact's raw-syscall path to `arm64` — `svc #0`, number in `x8`, args in `x0`–`x5`. Watching the number for `write` change from 1 to 64 makes "syscall numbers are per-arch" permanent knowledge.
2. Write the same program with no libc at all: `gcc -nostdlib -static`, provide your own `_start`, exit via raw `SYS_exit_group`. It will be a few hundred bytes and it will run. That is the kernel ABI standing alone.
3. Build one small service two ways — glibc/Debian and musl/Alpine — and benchmark DNS-heavy and thread-heavy workloads. Measure the differences this lesson describes rather than trusting the prose.
4. Deliberately reproduce `GLIBC_2.34 not found`: build on `debian:bookworm`, run on `debian:bullseye-slim`, then fix it by matching the bases. Ten minutes, and you will recognize the error instantly forever. Follow it with `strace -f -e trace=%network` on a container with a Kubernetes DNS problem, reading the `sendto`/`recvfrom` pattern against `ndots:5` — the highest-value strace habit for cluster work.

### Further reading

- [`syscall(2)` — man7.org](https://www.man7.org/linux/man-pages/man2/syscall.2.html) — the authoritative per-architecture calling-convention table. Bookmark this; it is the page you will actually re-open, and it covers arm64/riscv as well as x86-64.
- [`vdso(7)` — man7.org](https://man7.org/linux/man-pages/man7/vdso.7.html) — exactly which symbols the vDSO exports on each architecture, and why. Settles "is this a syscall or not" arguments definitively.
- [Anatomy of a System Call, Part 1 — LWN](https://lwn.net/Articles/604287/) — traces `read()` from the `syscall` instruction through `entry_SYSCALL_64` into `sys_call_table` and the actual kernel function. The best available walkthrough of the other side of the door.
- [Functional differences from glibc — musl wiki](https://wiki.musl-libc.org/functional-differences-from-glibc.html) — musl's own honest list. Thread stacks, DNS, `dlclose`, stdio, locales. Read this *before* your next Alpine migration, not after the incident.
- [.NET RID catalog — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/core/rid-catalog) — documents `linux-musl-x64`/`linux-musl-arm64` and, importantly, the .NET 8+ portable RID graph change that makes glibc-only native assets fail at runtime rather than at build.
- [Linux kernel stable ABI documentation](https://docs.kernel.org/admin-guide/abi-stable.html) — the actual guarantee in the kernel's own words ("backward compatibility ... guaranteed for at least 2 years"), rather than the folklore version of it.
- [glibc vs. musl — Chainguard Academy](https://edu.chainguard.dev/chainguard/chainguard-images/about/images-compiled-programs/glibc-vs-musl/) — a container-vendor's practical framing of the same tradeoff, focused on what breaks in images specifically.

### Bridge to L02

You now know there is exactly one door and how to watch it. L02 walks through the door you will use most: **process lifecycle**. `fork()` and the copy-on-write trick that makes duplicating an address space cheap; `exec()` replacing your image in place while keeping your pid and your fds; why the gap between them is the whole design rather than an accident. Then the reaping contract — `wait()`, exit codes, and why a child that exits stays in the process table as a **zombie** until someone collects its status. That leads directly to the pid-1 problem that bites everyone who runs an app as the container entrypoint without an init: nobody reaps orphans, and `SIGTERM` from `docker stop` does not do what you assume, because pid 1 has no default signal handlers. Every one of those is a syscall, and after this lesson you can watch all of them go through the window.
