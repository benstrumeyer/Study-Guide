# The Filesystem: Inodes, Links, and Mounts
> **A filename is not a file**: the file is an anonymous numbered object, the name is just a pointer to it, and once you internalize that, half of Linux's "impossible" production behavior becomes obvious.

**Tier:** Novice  ·  **Lesson handle:** Reproduce a deleted-but-open file on a real filesystem, prove with `df` and `lsof +L1` that the space is still gone, and reclaim it without restarting the process.

---

## Intuition

Picture a warehouse. Every item that exists is in a numbered bin — bin 8842, bin 9007 — and the bin number is the item's only real identity. Nothing is written on the item itself; the bins are anonymous.

Out front there is an index: a paper card file. Each card says a human-readable name and a bin number. "app.log → 8842." That is the entire relationship between the name you type and the thing that exists. A directory is that card file. It is not a container; nothing lives "inside" it. It is a lookup table from names to bin numbers, and it is itself stored in a bin.

Two cards can name the same bin. "app.log → 8842" and "app.log.bak → 8842" are not a file and a copy of a file; they are two names for one item. The warehouse keeps a tally on the bin itself: how many cards currently point here. That tally is the link count.

Now the part that matters. There is also a clerk's desk. When a process opens a file, a clerk takes out a claim ticket on that bin and holds it. The warehouse rule for destroying an item is strict and has two conditions, not one: **zero cards pointing at the bin, AND zero clerks holding tickets.** Only when both hit zero does the item get shredded and the space reclaimed.

So when you run `rm app.log`, you did not delete a file. You tore up a card. That is literally the name of the syscall: `unlink`. If a daemon opened that file an hour ago and still holds the fd, the link count went to zero but the open count is still one, so the bins stay allocated — invisible, unnameable, unreachable by any path, and still consuming every byte of your disk. The daemon happily keeps appending to it. `df` reports the disk full. `du` walks the card file, finds nothing, and reports the disk nearly empty. They are both right.

That is the single most common "the disk is full and I can't find anything" incident in Linux production, and it is not a bug — it is the deletion rule working exactly as specified. Everything else here (hard links, symlinks, the atomic-rename durability idiom, the `df`/`du` disagreement) falls out of the same structure.

---

## What's actually happening

### The inode is the file

An **inode** is a fixed-size metadata record on disk. It holds: file type, mode bits, owner uid/gid, size, timestamps, the **link count**, and the pointers to the data blocks. It does *not* hold the name. Names live only in directories. A **directory** is a file whose contents are a table of `(name, inode number)` pairs — **directory entries**, or dentries. That is why `.` and `..` are real entries and why the link count of a fresh directory is 2 (its name in the parent, plus its own `.`), rising by one for every subdirectory that adds a `..`.

```bash
stat -c '%i %h %n' /etc/hostname     # inode number, link count, name
ls -lai /var/log | head             # -i shows the inode number per entry
```

### The map: two hard links, a symlink, and a ghost

```
DIRECTORY /var/log  (itself a file whose data is a name->inode table)

   name            inode
   ------------    -----
   .                1201
   ..                210
   app.log          8842 --------+
   app.log.bak      8842 --------+           INODE 8842
   latest.log       9007 ---+    |         +----------------------+
   (old.log was here)       |    +-------->| mode    0644         |    DATA BLOCKS
        ^                   |              | uid     1000         |    +-----------+
        |                   |              | nlink   2   <--- two |--->| block 40  |
   rm tore up this          |              | size    4096   cards |--->| block 41  |
   card only                |              | blocks -> 40,41      |    +-----------+
                            |              +----------------------+
                            |
                            |                INODE 9007  (symbolic link)
                            +-------------> +-----------------------+
                                            | mode    0777 (lrwx)   |
                                            | nlink   1             |
                                            | target  "app.log"     |  <- just TEXT.
                                            +-----------------------+     Resolved at
                                                                          open() time.
                                                                          Nothing checks
                                                                          it points at
                                                                          anything.

DELETED-BUT-OPEN  (the ghost):  rsyslogd pid 914 still holds fd 7

   NO directory entry anywhere -----> +----------------------+
                                      | inode   8899         |    +-----------+
   /proc/914/fd/7 -> /var/log/old.log | nlink   0            |--->| block 90  |
                     (deleted)        | open fds 1           |    |  ...  2GB |
                                      +----------------------+    +-----------+

   nlink == 0 BUT open fds > 0  =>  blocks NOT freed  =>  df still reports full.
   No path reaches this inode. du cannot see it. The bytes are still on the disk.
```

### unlink() is not delete

The contract, verbatim from `unlink(2)`:

> If that name was the last link to a file and no processes have the file open, the file is deleted and the space it was using is made available for reuse. If the name was the last link to a file but any processes still have the file open, the file will remain in existence until the last file descriptor referring to it is closed.

Two independent reference counts. The on-disk `nlink` and the in-kernel open-fd count. Space is freed when **both** are zero. There is no syscall named `delete`.

This is not an edge case — it is load-bearing. `tmpfile(3)` creates a file and immediately unlinks it, so it cannot leak on crash; `O_TMPFILE` creates one with no name at all, and `linkat` can give it one later. Self-cleaning temp files are built on this rule.

### Hard links vs symbolic links

A **hard link** is a second directory entry pointing at the same inode. It is not a reference to the first name; there is no "original." Both names are peers, and `nlink` counts them.

```bash
echo hi > a; ln a b            # hard link
stat -c '%i %h' a b            # same inode, nlink 2
rm a; cat b                    # still there. nlink 1.
```

Two hard restrictions, both structural:
- **Hard links cannot cross filesystems.** A directory entry stores an inode *number*, and inode numbers are only meaningful within one filesystem. Inode 8842 on `/` and inode 8842 on `/var` are different files. There is nowhere in the entry to store "and by the way, a different device."
- **Hard links to directories are forbidden** (except `.` and `..`, made by the kernel). Allowing them lets you build a cycle in the directory graph — and the tree has no cycle detection, no back-pointer from inode to name, and no garbage collector. `find`, `rm -r`, and every tree walker would loop forever, and a disconnected cycle could never be reclaimed.

A **symlink** is a different thing entirely: its own inode, whose data is a *string*, resolved at open time, every time. It can point across filesystems, at a directory, or at nothing at all — nothing validates it, and `ln -sf /nonexistent x` succeeds. A symlink is a dangling pointer with no type safety, which is why symlink attacks (below) exist. `stat -c '%i' link` gives the symlink's own inode; `stat -Lc '%i' link` follows it to the target's.

### rename() and the write-temp-then-rename idiom

`rename(2)` within a single filesystem is **atomic**: it swaps a name onto a different inode with no observable intermediate state. From `rename(2)`: if the destination exists it "will be atomically replaced, so that there is no point at which another process attempting to access newpath will find it missing."

That gives you the standard durable-update idiom: write a temp file, then rename it over the target — a concurrent reader sees either the entire old file or the entire new file, never a truncated one. But atomic is not the same as durable. Atomicity says *observers never see a half state*; durability says *it survives a power cut*. `rename` gives you the first for free and the second not at all. You must:

1. `fsync` the **file** — otherwise the rename can hit disk before the data does, and you crash into a correctly-named empty or garbage file. This exact class of bug is what the ext4 delayed-allocation controversy was about.
2. `fsync` the **directory** — the rename is a change to the *directory's* data (the name table), and that is a different inode. Syncing the file does not sync the directory entry pointing at it.

Cross-filesystem `rename` fails with **EXDEV** — same reason hard links can't cross: the entry can only hold an inode number, and moving means copy-then-unlink, which is neither atomic nor free. `mv` transparently does the copy+unlink fallback for you; `rename(2)`, and every language wrapper over it (`fs.rename`, `File.Move`, `os.rename`), returns the error.

### One tree, not drive letters

There are no drive letters. There is one tree rooted at `/`, and a **mount** grafts a filesystem onto a directory in that tree. `/`, `/var`, an NFS share, and a USB stick are all just subtrees. A path never tells you which device you are on.

```bash
findmnt -T /var/log/app.log  # WHICH filesystem does this path live on
cat /proc/mounts             # the kernel's own view; /etc/mtab is a symlink to it
stat -c '%d %i' file         # device id + inode = a file's true unique identity
```

Two things that surprise people coming from drive letters. **Mounting over a non-empty directory hides its contents** — the files are still there, still consuming blocks, unreachable while the mount is on top, so `du` cannot see them but `df` counts them (to look underneath: `mount --bind / /mnt`). And **crossing a mount is invisible**, which is why `du` needs `-x` to stay on one filesystem; without it, `du -h /` on a container host wanders into every bind mount and reports nonsense.

### Bind mounts, tmpfs, overlayfs

- **bind mount** — `mount --bind /src /dst` makes one subtree appear at a second location. Not a copy, not a symlink: a second view of the same inodes. This is what a Docker `-v /host/path:/container/path` volume is.
- **tmpfs** — a filesystem that lives in RAM/swap. `/dev/shm`, `/run`, often `/tmp`. Fast, and gone on reboot. It counts against memory, not disk, which is why filling `/dev/shm` in a container gets you OOM-killed rather than ENOSPC.
- **overlayfs** — the container image mechanism, and the one worth knowing. It unions a read-only stack (`lowerdir` — your image layers) with a writable layer (`upperdir` — the container) into a `merged` view. First write to an existing file triggers a **copy-up**: the *whole file* is copied from lower to upper, because overlayfs works at file granularity, not block. Delete a file from the image and you get a **whiteout** entry in the upper layer — the file is still fully present in the lower layer, so images never shrink by deleting in a later `RUN`. See [`../../docker/_index.md`](../../docker/_index.md).

The container consequence: that writable layer is a directory on the *host* filesystem (typically under `/var/lib/docker/overlay2`), so a container writing 40 GB of logs fills the *host* disk. There is no per-container disk quota by default. The container is not a VM; it has no disk of its own.

### df vs du disagree, and both are correct

`df` asks the filesystem's superblock: how many blocks are allocated. `du` walks the directory tree and adds up what it finds. They measure different things, so they diverge whenever allocated blocks are not reachable by a name:

| Cause | Direction | Why |
| --- | --- | --- |
| Deleted-but-open files | `df` > `du` | nlink 0, blocks held, no name to walk |
| Files hidden under a mount | `df` > `du` | mounted-over, still allocated |
| Reserved blocks (ext4 ~5% for root) | `df` full at ~95% | tune with `tune2fs -m 1` |
| Sparse files | `du` < apparent size | holes allocate no blocks; cf. `du --apparent-size` |
| Hard links | `du` counts once | `du` dedups by inode; `du -l` counts every link |
| `du` without `-x` | `du` > `df` | wandered onto other filesystems |

### Inode exhaustion

The inode table on ext4 is sized at `mkfs` time and **cannot be grown**. Run out of inodes and every create fails with **ENOSPC** — "No space left on device" — while `df -h` cheerfully shows 60% free and `df -i` shows 100% IUSE.

Each file, however tiny, consumes one inode. Small-file workloads eat them: mail spools, cache directories, CI workspaces, and — the one that will bite you — `node_modules`. A single mid-size monorepo `node_modules` tree is routinely 200k+ files. Three stale CI checkouts on one build box and the filesystem is out of inodes with the disk half empty. XFS and btrfs allocate inodes dynamically and mostly dodge this; ext4 does not. On ext4 the only fix after the fact is delete files or reformat with `mkfs.ext4 -i` at a smaller bytes-per-inode ratio.

```bash
# find the inode hogs
sudo du -x --inodes --max-depth=3 / 2>/dev/null | sort -rn | head -20
```

### Permission bits, and what rwx means on a directory

Mode is 12 bits: setuid, setgid, sticky, then rwx for user/group/other. The kernel checks *one* class: are you the owner? use user bits, done. In the group? use group bits, done. Otherwise other bits. It does not union them — being in the group can give you *less* access than "other." On a **directory**, the bits mean something entirely different, and this is where instincts break:

- **`x` (execute) = traverse.** Permission to resolve a name through this directory. Without `x` you cannot access *anything* beneath it, even if you know the exact path and the target is world-readable. `--x` directories (`0711`) are a real pattern: you may pass through, you may not list.
- **`r` (read) = list.** You can read the name table. Note: `r` without `x` gets you names and nothing else — you cannot `stat` them.
- **`w` (write) = create and delete entries.** And here is the trap: **deleting a file is a write to the directory, not to the file.** If you have `w` on a directory, you can `rm` a root-owned `0400` file inside it. You never touched the file — you edited the name table. Conversely, `w` on a file plus no `w` on its directory means you can empty it but not remove it.

That last fact is why `/tmp` needs the **sticky bit** (`1777`, shown as `drwxrwxrwt`). Every user needs `w` on `/tmp` to create files — which would otherwise let anyone delete anyone's. Sticky restricts unlink/rename in that directory to the file's owner, the directory's owner, or root.

**setuid** (`u+s`) on an executable runs it as the file's owner — the mechanism behind `passwd` and `sudo`, and a permanent audit target. **setgid on a directory** is the useful variant: new files inside inherit the directory's group, which is how shared team directories work. Both are ignored on shell scripts, and ignored entirely under `nosuid` (as container filesystems usually are). **umask** is a subtractive mask on creation: the default `022` turns a requested `0666` into `0644`. It masks; it never adds. This is why the file your code creates with mode `0666` is `0644` on disk, and your "wrong permissions" bug is in the umask, not the `open` call.

**Ownership** is uid/gid — plain integers. The *number* is what the kernel stores; names come from `/etc/passwd`. This is why a bind-mounted volume shows files owned by "1000" or by a random host username inside a container: the container resolves the same integer against its own `/etc/passwd`. UID 0 inside a container is UID 0 on the host unless user namespaces remap it.

**ACLs** (`getfacl`/`setfacl`) extend this when three classes are not enough — per-user entries plus **default ACLs** that new children inherit; a file with one shows a `+` in `ls -l`. They are the closest thing to NTFS ACLs, are not always preserved by `cp` (need `--preserve=all`) or tar, and are worth knowing exist and otherwise avoiding.

### Path resolution, TOCTOU, and symlink attacks

Resolving `/var/log/app.log` is a loop: start at a directory (root for absolute, cwd for relative), then for each component, check `x` on the current directory, look the name up in its table, get the inode; if it is a symlink, splice the target in and keep going (bounded at 40 links, then ELOOP). The security consequence: **the path is resolved fresh at every syscall, and it can change between your syscalls.** This is a **TOCTOU** race:

```c
if (access("/tmp/f", W_OK) == 0)   // check: it's my file, safe
    fd = open("/tmp/f", O_WRONLY); // use:  attacker swapped /tmp/f -> /etc/passwd
```

Between those two lines an attacker with `w` on `/tmp` replaces the name with a symlink. `access()` then `open()` is a documented anti-pattern for exactly this reason. Never validate a path and then act on the path. The fixes: open first and check the **fd** with `fstat` (an fd is bound to an inode and cannot be swapped out from under you); `O_NOFOLLOW` to fail with ELOOP if the final component is a symlink; `openat(dirfd, "name", ...)` to resolve relative to a held directory fd so the parent cannot be swapped; and `openat2(2)` with `RESOLVE_NO_SYMLINKS` or `RESOLVE_BENEATH`.

That last one is the modern answer to "sanitize this untrusted path," and it is what you want for anything unzipping user-supplied archives — the classic zip-slip is a `../../` or symlink entry that a naive extractor happily follows out of the target directory.

### Case sensitivity

Linux filesystems are **case-sensitive**: `Button.tsx` and `button.tsx` are two different files with two different inodes. Windows (NTFS) and macOS (APFS) default to **case-insensitive but case-preserving** — they store the case you typed and ignore it when matching. So `import Button from './components/button'` when the file is `Button.tsx` works perfectly on your Windows box, works in review, and fails in CI with `Module not found` — or worse, works in CI and silently ships two copies of the module because the bundler resolved both spellings to distinct modules. Worse still, `git mv Button.tsx button.tsx` on Windows may record nothing (git sees no change), so the rename never reaches the repo and the Linux build stays broken in a way you cannot reproduce locally. Mitigations: `git config core.ignorecase false` (surfaces the change, does not fix the OS), a CI case lint, or building in a Linux container locally so the resolver is the real one.

---

## The workflow (copy this)

The "disk is full" triage. In order. Do not skip step 2.

1. **Find the actual filesystem.** `df -h` is a list of filesystems, not a number. A path tells you nothing about which one it's on.
   ```bash
   df -h
   findmnt -T /var/log        # which filesystem backs this exact path
   ```

2. **Check inodes before anything else.** Ten seconds, and it settles whether you are chasing bytes or files.
   ```bash
   df -i                      # IUSE% 100 with df -h showing free space = inode exhaustion
   ```

3. **Check for deleted-but-open files.** Do this *before* you go hunting with `du`, because `du` structurally cannot find them.
   ```bash
   sudo lsof +L1                        # every open file with link count < 1
   sudo lsof -nP 2>/dev/null | grep -i deleted
   ```
   Read the SIZE column. If one process is holding 30 GB, you are done — go to step 6.

4. **Walk the tree, one filesystem only.** The `-x` is not optional; without it you will follow bind mounts into other filesystems and misread the result.
   ```bash
   sudo du -xh --max-depth=1 / 2>/dev/null | sort -h | tail -15
   # then descend into the biggest one and repeat
   ```

5. **Reconcile `df` against the `du` total.** If they agree, you found it — it's a real file, delete or rotate it. If `df` is much larger than `du`, the space is unreachable: deleted-but-open (step 3), reserved blocks (`tune2fs -l /dev/sda1 | grep -i reserved`), or files hidden under a mount:
   ```bash
   sudo mount --bind / /mnt && sudo du -xhd1 /mnt   # see what mounts are covering
   ```

6. **Reclaim without downtime.** For a deleted-but-open file, truncate it through `/proc`. This frees the blocks immediately; the process keeps its fd and never notices.
   ```bash
   sudo ls -l /proc/<PID>/fd | grep deleted        # find the fd number
   sudo truncate -s 0 /proc/<PID>/fd/<N>           # or:  : > /proc/<PID>/fd/<N>
   df -h                                            # space is back
   ```
   If truncation is not safe (the process seeks by offset), restart it or send the signal it uses to reopen its logs: `kill -HUP <PID>`.

7. **Fix the cause, not the symptom.** A deleted-but-open log means something `rm`'d a file a daemon holds. Fix the rotation config — `create` + `postrotate kill -HUP` (rename, then tell the daemon to reopen; no lost lines) or `copytruncate` (copy then truncate in place; loses whatever is written in the gap, but works for daemons that cannot be told to reopen). In containers, set the log driver cap instead: `--log-opt max-size=10m --log-opt max-file=3`.

8. **Add the alarm.** Alert on both `df` **and** `df -i`. Almost nobody monitors inodes until it takes them down once.

---

## Produce the artifact

### Part 1 — Kill your own disk, then get it back

Run this on a Linux box or in a container (`docker run --rm -it debian:bookworm bash`; install `lsof` and `procps`). Every step is reversible.

```bash
mkdir -p /tmp/inode-demo && cd /tmp/inode-demo
df -h /tmp | tail -1                    # --- baseline

# --- create a 2 GB log
fallocate -l 2G big.log || dd if=/dev/zero of=big.log bs=1M count=2048
stat -c 'inode=%i nlink=%h size=%s' big.log
df -h /tmp | tail -1                    # 2 GB gone. Expected.

# --- a "daemon" that holds an append fd, exactly like rsyslogd or your app
bash -c 'exec 3>> /tmp/inode-demo/big.log
         while :; do echo "$(date +%T) still writing" >&3; sleep 1; done' &
HOLDER=$!
sleep 2
ls -l /proc/$HOLDER/fd/3                # -> /tmp/inode-demo/big.log

# --- the incident: someone frees up space
rm big.log
ls -l big.log                           # No such file. The name is gone.
df -h /tmp | tail -1                    # STILL 2 GB gone.
du -xhd1 /tmp                           # du sees nothing. It has no name to walk.

# --- find the ghost
lsof +L1 | head                         # NLINK column = 0; fd -> ...big.log (deleted)
stat -c 'nlink=%h size=%s' /proc/$HOLDER/fd/3   # nlink=0, size still ~2G

# --- reclaim WITHOUT killing the process
truncate -s 0 /proc/$HOLDER/fd/3
df -h /tmp | tail -1                    # space is back, process never noticed
stat -c 'size=%s' /proc/$HOLDER/fd/3    # small again, and still growing

# --- cleanup: closing the last fd finally destroys the inode
kill $HOLDER
lsof +L1 | grep big.log                 # gone. Both counts hit zero.
```

### Part 2 — The durability idiom, correctly

Every "atomic save" that skips the two `fsync`s is a data-loss bug waiting for a power cut.

```c
// atomic_write.c —  cc -o atomic_write atomic_write.c
#define _GNU_SOURCE
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int durable_write(const char *dir, const char *name, const char *buf, size_t len) {
    char tmp[4096], final[4096];
    snprintf(tmp,   sizeof tmp,   "%s/.%s.tmp", dir, name);
    snprintf(final, sizeof final, "%s/%s",      dir, name);

    int fd = open(tmp, O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd < 0) return -1;
    if (write(fd, buf, len) != (ssize_t)len) { close(fd); return -1; }

    if (fsync(fd) < 0) { close(fd); return -1; }   // 1. DATA is durable
    if (close(fd) < 0) return -1;                  //    close does NOT flush

    if (rename(tmp, final) < 0) return -1;         // 2. NAME swaps atomically
                                                   //    readers see old or new, never half

    int dfd = open(dir, O_RDONLY | O_DIRECTORY);   // 3. the rename changed the
    if (dfd < 0) return -1;                        //    DIRECTORY's data — a different
    if (fsync(dfd) < 0) { close(dfd); return -1; } //    inode, needing its own fsync
    close(dfd);
    return 0;
}

int main(void) {
    const char *s = "{\"committed\":true}\n";
    return durable_write("/tmp/inode-demo", "state.json", s, strlen(s)) == 0 ? 0 : 1;
}
```

Skip step 1 and a crash gives you a correctly-named file full of zeros. Skip step 3 and a crash gives you a file that exists on disk with no name pointing at it — your write vanishes even though `rename` returned success.

### Step-by-step trace

1. `fallocate` allocates blocks and creates one directory entry: `nlink=1`, open fds `0`. `df` drops 2 GB.
2. The background shell's `exec 3>>` opens the file: `nlink=1`, open fds `1`. The kernel now holds a reference to the inode independent of any name.
3. `rm big.log` calls `unlink("big.log")`. The kernel removes the entry from `/tmp/inode-demo`'s name table and decrements `nlink` to `0`. It then checks the open count — it is `1` — so it does **not** free the blocks.
4. The inode is now unreachable by path. `du` walks names; there is no name; `du` reports nothing. `df` reads the superblock's allocated-block count; the blocks are still allocated; `df` reports 2 GB used. Neither tool is wrong.
5. `lsof +L1` filters open files by `nlink < 1`, which is exactly this state. `/proc/$HOLDER/fd/3` is a *magic link* — it points at the inode itself, not at a path, so it still resolves after the name is gone. The kernel appends `(deleted)` when it renders it.
6. `truncate -s 0 /proc/$HOLDER/fd/3` opens the magic link fresh and truncates the inode to length zero. The kernel frees the data blocks. The holder's fd 3 is untouched and keeps appending at its own offset — the file becomes sparse, and `df` is immediately correct again.
7. `kill $HOLDER` closes fd 3. Open count hits `0`. `nlink` is already `0`. Both conditions met: the kernel destroys the inode and returns it to the free list. Only *now* is the file deleted.

---

## Pitfalls

**1. `rm` the big log, `df` unchanged.**
**Symptom:** You delete a 40 GB log to free space. `df` reports the same 100% full. `du` finds nothing.
**What happens:** `nlink` is 0, but the daemon's fd keeps the inode and its blocks alive. Unreachable and unfreed.
**Fix:** `lsof +L1` to find it, `truncate -s 0 /proc/PID/fd/N` to reclaim now, then `kill -HUP` or restart so it reopens a real file. Then fix rotation so it stops recurring.

---

**2. ENOSPC with the disk half empty.**
**Symptom:** Writes fail with "No space left on device." `df -h` shows 55% used.
**What happens:** Inode exhaustion. ext4's inode table is fixed at `mkfs` and cannot grow. Small-file workloads — CI checkouts, caches, `node_modules` — exhaust it long before the bytes run out.
**Fix:** `df -i` to confirm; `du -x --inodes --max-depth=3 /` to find the hog; delete stale trees. Prevent by monitoring `df -i`, pruning CI workspaces, and using XFS (dynamic inodes) for build boxes.

---

**3. `rename()` fails with EXDEV.**
**Symptom:** `fs.rename('/tmp/upload', '/data/uploads/f')` throws `EXDEV: cross-device link not permitted`. It worked on your Windows dev box; it fails in the container where `/tmp` is tmpfs and `/data` is a volume.
**What happens:** A directory entry stores only an inode number, which is meaningless on another filesystem. Rename cannot cross a mount, ever.
**Fix:** Stage the temp file **in the destination directory** (`/data/uploads/.f.tmp`), not in `/tmp`. That's a same-filesystem rename and stays atomic. If you must cross, copy+fsync+rename+unlink and accept it is not atomic.

---

**4. Assuming `rm -rf` freed the space.**
**Symptom:** Cleanup script runs nightly, disk usage never drops.
**What happens:** Same rule as #1, at scale — every file held open by a running process survives its own deletion. Container writable layers are a special case: `docker rm` frees the layer, `rm` inside a running container may not free anything the process still holds.
**Fix:** Verify with `df` after cleanup, not by trusting the exit code. Alert on the *delta*, not the run.

---

**5. `copytruncate` losing log lines.**
**Symptom:** Rotated logs are missing entries at the boundary; occasional truncated/garbled lines.
**What happens:** `copytruncate` copies the file, then truncates it in place. `logrotate(8)` names the flaw directly: there is a window between the copy and the truncate in which writes are lost. Worse, a daemon holding an `O_APPEND`-less fd keeps writing at its old offset, so the truncated file gets a multi-gigabyte sparse hole.
**Fix:** Prefer `create` + `postrotate kill -HUP` — rename the file (the daemon's fd follows the inode, no lines lost), then signal it to reopen. Use `copytruncate` only for daemons that genuinely cannot reopen.

---

**6. Case-sensitivity breaks CI.**
**Symptom:** Builds green on your Windows machine, `Module not found: ./components/button` in CI. Or the bundle mysteriously contains a module twice.
**What happens:** NTFS matches case-insensitively; ext4 does not. `button.tsx` and `Button.tsx` are distinct inodes on Linux. Git on Windows may not even record the rename.
**Fix:** Build in a Linux container locally. Add a case-sensitivity lint. `git config core.ignorecase false` so renames get recorded; fix existing ones with `git mv Button.tsx tmp && git mv tmp button.tsx`.

---

**7. A container fills the host disk.**
**Symptom:** One noisy service goes down, and every unrelated container on the box goes down with it.
**What happens:** The container's writable overlay layer is a directory on the host filesystem. There is no per-container quota by default. Logs, temp files, and copy-ups all land on the host's `/var/lib/docker`. The container is not a VM and has no disk of its own.
**Fix:** Cap the log driver (`--log-opt max-size=10m --log-opt max-file=3`), mount scratch as tmpfs with a size limit, put `/var/lib/docker` on its own filesystem so a runaway container can't take down the host's root, and alert on it.

---

**8. "Atomic" writes that lose data on power loss.**
**Symptom:** After an unclean shutdown, config or state files that were written with the write-temp-then-rename idiom are zero-length or full of nulls.
**What happens:** `rename` is atomic with respect to *observers*, not with respect to *crashes*. Without `fsync(fd)`, delayed allocation can put the rename on disk before the data. Without `fsync(dirfd)`, the directory entry itself may never land.
**Fix:** fsync the file, rename, fsync the directory — all three. Or use a library/database that already did this correctly, which is the honest recommendation for anything that matters.

---

## Coming from Windows

**Drive letters vs one tree.** `C:\` and `D:\` are separate namespaces with separate roots. Linux has exactly one root and grafts filesystems into it with mounts, so `/var/log` might be the same disk as `/`, an NFS share, or a tmpfs — the path does not say, and `findmnt -T <path>` is how you ask. The Windows analogue you may never have used is a mounted volume folder, which is the same idea.

**Mandatory vs advisory locking — the deep one.** Windows opens files with a share mode, and the default denies deletion. This is why you cannot delete a file open in Notepad, why an upgrade "requires a reboot," and why `MoveFileEx` has a `DELAY_UNTIL_REBOOT` flag at all. That behavior trained an instinct: *the OS protects open files.*

Linux has no such protection. `unlink` on an open file always succeeds. The name goes; the file lives on as long as an fd is held. This flips two conclusions. First, you can replace a running binary or a live shared library — the process keeps the old inode until it exits, which is why `apt upgrade` almost never needs a reboot and why `needrestart` exists to tell you which processes still hold deleted libraries. Second, nothing stops `rm` from silently leaking your disk: Windows would have thrown "file in use," Linux says "done," and the space stays gone. That is Pitfall #1, and the reason your Windows instincts are actively misleading here. Linux locks (`flock`, `fcntl`) are **advisory** — they work only if every participant checks, and they do not stop `rm`.

**NTFS ACLs vs POSIX mode bits.** NTFS gives you per-principal ACEs with inheritance, allow/deny ordering, and ~14 distinct rights. Linux's default is 9 bits across 3 classes, and the kernel checks *one* class — owner, else group, else other, no union. POSIX ACLs get you closer, but they are optional, not always preserved by `cp`/`tar`, and rare in practice. Do not model an NTFS permission scheme on Linux; model users and groups instead (L05).

**Case-insensitive-but-case-preserving vs case-sensitive.** NTFS stores your capitalization and ignores it when matching. ext4 does not — two spellings are two files. This is the trap that breaks CI while your local build is green.

**Path separators and MAX_PATH.** `/` vs `\`, and `\` is a legal filename character on Linux — so a Windows-produced path used as a Linux filename creates one file named `a\b\c.txt`. Linux allows any byte in a filename except `/` and NUL, including newlines and leading dashes. Limits: 255 bytes per component, ~4096 per path — versus Windows' 260-char `MAX_PATH` (opt-out via long-path support or the `\\?\` prefix), the thing that made deep `node_modules` trees infamous on Windows. Always build paths with `path.join`/`Path.Combine`, never string concat.

**Junctions and symlinks need privilege.** Creating a symlink on Windows historically required admin or Developer Mode; junctions were the workaround. On Linux, `ln -s` is unprivileged for any user — which is exactly why symlink attacks in world-writable directories (Pitfall-adjacent, see TOCTOU above) are a Linux threat model and barely a Windows one.

---

## Terms used

- **inode** — the on-disk record that *is* the file: type, mode, uid/gid, size, timestamps, link count, and pointers to data blocks. Contains no name.
- **directory entry (dentry)** — one `(name → inode number)` row in a directory's table. A "filename" is nothing but this.
- **link count (`nlink`)** — how many directory entries point at an inode. `stat -c '%h'`.
- **hard link** — an additional directory entry for an existing inode. Peer, not copy. Cannot cross filesystems or target a directory.
- **symbolic link (symlink)** — its own inode whose data is a path *string*, resolved at open time. May dangle, may cross filesystems, may point at a directory.
- **unlink** — the syscall `rm` calls. Removes a name and decrements `nlink`. Frees blocks only if `nlink` and the open-fd count are both zero.
- **deleted-but-open** — inode with `nlink == 0` and open fds > 0. Blocks allocated, no path reaches it. `lsof +L1` finds it.
- **mount / bind mount** — grafting a filesystem onto a directory of the single tree (`/proc/mounts`, `findmnt`); a bind mount is a second view of an existing subtree, the mechanism behind Docker volumes.
- **tmpfs** — a RAM/swap-backed filesystem (`/dev/shm`, `/run`). Costs memory, not disk. Empty on boot.
- **overlayfs** — union of read-only `lowerdir` image layers and a writable `upperdir` into a `merged` view. First write to an existing file triggers a whole-file **copy-up**.
- **sparse file** — a file with unallocated holes. Apparent size exceeds allocated blocks; a reason `du` and `ls -l` disagree.
- **sticky bit** — on a directory (`1777`, `drwxrwxrwt`), restricts unlink/rename to the file's owner. What keeps `/tmp` safe.
- **setuid / setgid** — run an executable as its owner/group; setgid on a *directory* makes new files inherit the group. Ignored under `nosuid`.
- **umask** — subtractive mask applied to the mode at creation (`022` → `0666` becomes `0644`). Never adds bits.
- **TOCTOU** — time-of-check-to-time-of-use. A path validated in one syscall can be a different inode by the next. Hold fds, not paths.

---

## Going deeper

### Immediately relevant

- [`unlink(2)`](https://man7.org/linux/man-pages/man2/unlink.2.html) — the two-condition deletion rule in the kernel's own words; the whole lesson in one paragraph.
- [`inode(7)`](https://man7.org/linux/man-pages/man7/inode.7.html) — every field in the inode, including the mode bits and `st_nlink`, in one place.
- [`rename(2)`](https://man7.org/linux/man-pages/man2/rename.2.html) — the atomicity guarantee you rely on, plus EXDEV and the NFS caveat that breaks it.
- [`lsof(8)`](https://linux.die.net/man/8/lsof) — read the `+|-L` section; `+L1` is the single flag that turns a four-hour disk-full incident into a four-minute one.
- [`path_resolution(7)`](https://man7.org/linux/man-pages/man7/path_resolution.7.html) — the exact algorithm behind every path you have ever typed, including why `x` on a directory means traverse.

### Variations worth building

- [`openat2(2)`](https://man7.org/linux/man-pages/man2/openat2.2.html) — build a path sanitizer with `RESOLVE_BENEATH` and `RESOLVE_NO_SYMLINKS` instead of string-checking for `../`. The correct fix for zip-slip.
- [Docker OverlayFS storage driver](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/) — read the copy-up and whiteout sections, then find your container's writable layer under `/var/lib/docker/overlay2` on a real host. See also [`../../docker/_index.md`](../../docker/_index.md): image layers are this lesson's mount and link mechanics wearing a different name.
- [`logrotate(8)`](https://linux.die.net/man/8/logrotate) — write both configs for one service (`create`+`HUP` and `copytruncate`), rotate under load, and diff the line counts. You will see the lost window.
- [`acl(5)`](https://man7.org/linux/man-pages/man5/acl.5.html) — set a default ACL on a shared directory and watch new files inherit it. The closest Linux gets to NTFS inheritance.
- [`findmnt(8)`](https://man7.org/linux/man-pages/man8/findmnt.8.html) — run `findmnt --poll` while starting a container and watch the overlay and bind mounts appear in real time.

### Further reading

- [Files are hard — Dan Luu](https://danluu.com/file-consistency/) — the survey of research showing that crash-consistent file writing is hard enough that you should use a library or a database, not raw syscalls. Read this before you hand-roll another atomic save.
- [ext4 and data loss — LWN](https://lwn.net/Articles/322823/) — the delayed-allocation controversy that established, publicly and painfully, why the rename idiom needs `fsync` and why "the filesystem will handle it" is not a durability model.
- [`proc(5)`](https://man7.org/linux/man-pages/man5/proc.5.html) — the `/proc/<pid>/fd` section: what magic links are, why they resolve after the name is gone, and why `truncate -s 0 /proc/PID/fd/N` works at all.
- [`symlink(7)`](https://man7.org/linux/man-pages/man7/symlink.7.html) — the full symlink semantics: which syscalls follow, which do not, and where the ambiguity bites.

### Bridge to L05

Every check in this lesson ended the same way: the kernel compared *your* uid and gid against the inode's. That comparison is the whole of file security so far, and it has an enormous hole in it — uid 0 skips the check entirely. L05 (**users, groups, capabilities, and the real security model**) takes apart what a uid actually is (an integer, resolved to a name by a file anyone can edit), why real/effective/saved uids exist and how setuid moves between them, and how **capabilities** dismantle all-or-nothing root into ~40 separate powers — so a process can bind port 80 with `CAP_NET_BIND_SERVICE` and nothing else. That is the model behind container users, `--cap-drop=ALL`, and why "just run it as root, it's only a container" is the assumption L05 will take away from you.
