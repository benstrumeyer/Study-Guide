# The Content-Addressable Store and Hard Links
> **One physical copy, infinite projects**: pnpm stores every file version once on disk and hard-links it into every project that needs it — that is the entire secret to its speed and efficiency.

**Tier:** Novice  ·  **Lesson handle:** Install the same large dependency in two separate projects, locate the store with `pnpm store path`, and demonstrate (via disk usage or inode inspection) that the package's files are shared rather than duplicated.

---

## Intuition

Imagine a library that owns exactly one physical copy of every book. When you check out a book, the library does not photocopy it and hand you the copy — it hands you a card that says "shelf B-7" and puts your name on the card. When your friend checks out the same book, they get their own card pointing to the same shelf B-7. Two borrowers, one book, zero duplication.

pnpm's global store works the same way. Every file from every package version you have ever installed lives exactly once inside the store, identified by the hash of its contents (that is what "content-addressable" means). When you run `pnpm install` in a project, pnpm does not copy those files into your `node_modules`. Instead it creates hard links — filesystem-level pointers — from `node_modules` back to the one true copy in the store. The bytes on disk are shared. The operating system's file table just records that two paths refer to the same physical data.

The practical consequences are dramatic:

- Installing the same package in ten projects costs roughly the disk space of one install.
- The second install of a package you already have in the store is nearly instant — every file already exists; pnpm only needs to create the hard links.
- Disk usage across a developer machine with many JavaScript projects drops sharply, sometimes by gigabytes.

This is the central mechanism that distinguishes pnpm from npm and Yarn Classic, both of which physically copy files on every install.

---

## What's actually happening

### The content-addressable store

When pnpm downloads a package, it unpacks the tarball and processes each file individually. For every file it computes a cryptographic hash of the file's contents (the exact algorithm is an internal detail; think of it as a fingerprint). The file is then stored at a path derived from that hash inside the global store directory.

Because the store key is the file's content hash, not the package name or version:

- Two packages that happen to contain the same file (common for license files, for example) share a single store entry.
- If a package releases a patch version in which only three files changed, only those three new file hashes are added to the store. The unchanged files continue to point to their existing store entries.
- Corrupted files are detectable: if a file's current bytes do not match its hash, pnpm knows it is stale.

The store is append-only in normal operation. Entries are never removed during `pnpm install` — only by explicit pruning commands (covered below).

### Hard links

A hard link is a directory entry that points directly to an inode — the kernel data structure that tracks a file's actual data blocks on disk. When two paths share an inode, they are indistinguishable from the kernel's perspective. Neither is "the original"; both are equally real. Deleting one does not affect the other, because the kernel only frees the data blocks when the inode's reference count drops to zero (i.e., all hard links are removed).

pnpm exploits this: after downloading (or locating) the store entry for a file, it calls the equivalent of `link(store_path, node_modules_path)` to create a new directory entry for the same inode. The bytes are not copied. The inode reference count increments by one. From `node_modules`'s perspective the file is fully present and readable. From the store's perspective nothing changed.

On a typical Linux or macOS filesystem this is a syscall that takes microseconds per file, regardless of file size. A 5 MB minified bundle hard-links in the same time as a 1 KB JSON manifest.

### Reflinks and copy fallback

Hard links have one important constraint: both paths must live on the same filesystem volume. If your store and your project are on different drives (or in some containerized environments where the store is mounted separately), a hard link is impossible.

pnpm handles this gracefully with a fallback hierarchy:

1. **Hard link** — tried first, used whenever store and project share a volume.
2. **Reflink (copy-on-write clone)** — on filesystems that support it (Btrfs, APFS, XFS with `reflink=1`), pnpm creates a reflink. A reflink is like a hard link in that no bytes are physically duplicated at creation time; the OS only materializes separate data blocks if one copy is written. This is nearly as efficient as a hard link.
3. **Full copy** — the last resort, used when neither hard link nor reflink is available. Performance and disk usage degrade to npm-level behavior, but correctness is maintained.

```mermaid
flowchart TD
    A["Need to place a file<br/>in node_modules"] --> B{"Store and project<br/>on same volume?"}
    B -->|Yes| C["Hard link<br/>(instant, zero-copy)"]
    B -->|No| D{"Filesystem supports<br/>reflinks?<br/>(Btrfs, APFS, XFS)"}
    D -->|Yes| E["Reflink<br/>(copy-on-write clone)"]
    D -->|No| F["Full copy<br/>(npm-level performance)"]
```
*pnpm always tries the fastest option first and only falls back when the filesystem forces it to.*

You can check which strategy pnpm will use with `pnpm store path` and by noting whether the store lives on the same volume as your projects. In most single-machine setups, hard links are used automatically with no configuration required.

### The package cache vs. the store

These two concepts are related but distinct:

- **The store** is the content-addressed file store described above. It holds actual file content, addressed by hash. This is the permanent, shareable backing data.
- **The package cache** (sometimes called the tarball cache) holds the raw `.tgz` tarballs downloaded from the registry, keyed by package name and version. Caching tarballs means pnpm does not re-download a package it has seen before — it unpacks the cached tarball and populates the store from it.

In practice you rarely need to distinguish them for day-to-day work. When people say "pnpm's cache," they usually mean the combination of both. The commands `pnpm store path` and `pnpm store prune` operate on the file store specifically.

### The virtual store

Inside each project's `node_modules`, pnpm creates a hidden directory called `node_modules/.pnpm`. This is the **virtual store** — a flat directory of every package at every version actually resolved in the project, each with its own `node_modules` subfolder containing its direct dependencies. The top-level `node_modules` contains only symlinks to entries in the virtual store for packages that your `package.json` directly declares. This layout is the subject of L04; for now just note that the virtual store entries are themselves populated by hard links from the global store.

---

## The workflow (copy this)

This procedure produces the concrete artifact: two projects sharing the same store files for a large package.

### Step 1 — Confirm pnpm is installed

```bash
pnpm --version
```

If you need to install pnpm, follow the official installation guide at pnpm.io (the recommended method varies by OS and changes over time; do not rely on a memorized command).

### Step 2 — Locate your global store

```bash
pnpm store path
```

This prints the absolute path to the store directory on your machine. On macOS it is typically somewhere under `~/Library/pnpm/store`; on Linux under `~/.local/share/pnpm/store`; on Windows under `%LOCALAPPDATA%\pnpm\store`. The exact path depends on your OS and configuration.

Save this path — you will reference it in later steps.

```
# Example output (yours will differ):
/Users/alice/Library/pnpm/store/v3
```

### Step 3 — Create two isolated projects

```bash
mkdir /tmp/proj-a /tmp/proj-b

cd /tmp/proj-a
pnpm init -y

cd /tmp/proj-b
pnpm init -y
```

### Step 4 — Install a sizable package in both projects

Pick any package with a reasonably large footprint so the disk difference is visible. `typescript` is a good choice — it is widely used and contains many files. Substitute any package you prefer.

```bash
cd /tmp/proj-a
pnpm add typescript

cd /tmp/proj-b
pnpm add typescript
```

Notice the second install is noticeably faster than the first. The files were already in the store; pnpm only created hard links.

### Step 5 — Compare disk usage

On macOS/Linux, use `du` to measure apparent disk usage:

```bash
# Disk used by project A's node_modules
du -sh /tmp/proj-a/node_modules

# Disk used by project B's node_modules
du -sh /tmp/proj-b/node_modules

# Disk used by both together
du -sh /tmp/proj-a/node_modules /tmp/proj-b/node_modules

# Actual combined size if you moved them all to one place:
du -sh /tmp/proj-a/node_modules /tmp/proj-b/node_modules | awk '{sum += $1} END {print sum}'
```

On most systems you will see that the combined `du` total is roughly what you would expect for two installs, but the *actual blocks used* is close to one install. This is because `du` counts blocks per inode, and when two paths share an inode only one set of blocks is counted (behavior varies slightly by OS and `du` flags — see Pitfalls).

### Step 6 — Inspect inodes to confirm sharing (Linux/macOS)

Find a specific TypeScript file and check its inode in both projects:

```bash
# Find the main TypeScript compiler binary in project A
FILEA=$(find /tmp/proj-a/node_modules -name "tsc" -not -type d | head -1)
FILEB=$(find /tmp/proj-b/node_modules -name "tsc" -not -type d | head -1)

# Print inode numbers
ls -i "$FILEA"
ls -i "$FILEB"
```

If hard links are active, the inode numbers will be **identical**. Same inode = same physical file on disk. That is the proof.

Also confirm the link count:

```bash
stat "$FILEA"
```

Look for `Links: 2` (or higher). A link count above 1 confirms this inode is referenced by more than one path — the store entry plus at least one project's `node_modules`.

### Step 7 — Inspect the store directly

```bash
STORE=$(pnpm store path)
ls "$STORE"
```

You will see a directory structure organized by hash. Browsing inside, you can find the actual files. The internal layout is an implementation detail and may change between pnpm versions — treat the store as opaque for everyday use, navigated via pnpm commands rather than manual browsing.

### Step 8 — Prune the store (optional)

```bash
pnpm store prune
```

This removes store entries that are no longer referenced by any installed project on this machine. It is safe to run at any time. It does not remove packages that any current `node_modules` depends on — only genuinely orphaned entries (e.g., from projects you have deleted or packages you have since upgraded).

After pruning, `pnpm store path` still works and the store is intact; it is simply smaller.

---

## Produce the artifact

Complete this observation log as you run the steps above. This is your proof-of-concept artifact for L03.

```
# L03 Artifact: Store and Hard Link Observation Log
# Date: _______________
# Machine: _______________

## Store location
pnpm store path output: _______________

## Package installed
Package name + version: _______________  (e.g., typescript@5.x.x)

## Disk usage
proj-a/node_modules size (du -sh):  _______________
proj-b/node_modules size (du -sh):  _______________

## Inode inspection
File inspected: _______________  (e.g., .../tsc)
Inode in proj-a: _______________
Inode in proj-b: _______________
Inodes match? [ ] YES  [ ] NO

## Link count
stat output "Links:" field: _______________
Link count > 1? [ ] YES  [ ] NO

## Speed observation
Approx time for first install (proj-a):  _______________
Approx time for second install (proj-b): _______________
Second install noticeably faster? [ ] YES  [ ] NO

## Conclusion (in your own words)
_______________________________________________
_______________________________________________
```

If the inode numbers match and the link count is greater than 1, you have directly observed the hard-link mechanism in action. The store works.

---

## Pitfalls

### Pitfall 1: `du` shows "full size" for both projects

**Symptom:** You run `du -sh` on each project's `node_modules` and both show what looks like the full package size. It seems like there is no sharing.

**Explanation:** `du` by default counts blocks per unique inode *within the scan*. When you run it on a single directory, it correctly accounts for hard links within that directory but does not know about inodes shared with other directories outside the scan. So each project looks like it occupies the full space on its own.

**Fix:** Run `du` over both directories in the same invocation: `du -sh /tmp/proj-a/node_modules /tmp/proj-b/node_modules`. Many versions of `du` will then count shared inodes only once, showing a combined total that is close to a single install's size. Or use the inode inspection approach (Step 6), which is unambiguous.

On macOS, the `--apparent-size` flag and behavior vary; rely on inode numbers as ground truth.

### Pitfall 2: Inode numbers differ between projects

**Symptom:** You compare inode numbers for the same file in both projects and they are different. Hard links do not appear to be working.

**Explanation:** The most common cause is that your store and your projects are on different filesystem volumes. Hard links cannot cross filesystem boundaries — they are a single-filesystem concept. This often happens when:

- Your store is on an external drive or a separate mount point.
- You are running inside a Docker container where the store is volume-mounted from the host but the project is on the container's overlay filesystem.
- On Windows, the store and project are on different drive letters.

**Fix:** Ensure both the store and your project directories are on the same filesystem. You can relocate the store by setting `store-dir` in your pnpm configuration (see L06 for configuration details). After moving the store to the same volume, reinstall and the hard links will work.

In cross-volume scenarios pnpm automatically falls back to reflinks or copies; you will not see an error, just no sharing.

### Pitfall 3: Editing a file in `node_modules` corrupts the store

**Symptom:** You directly edit a file inside `node_modules` (debugging, patching) and realize the change affects other projects.

**Explanation:** Because multiple `node_modules` paths share a single inode with the store, writing to a hard-linked file modifies the one physical copy that all projects see. This is almost never what you want.

**Fix:** Never edit files inside `node_modules` directly. For patching, use `pnpm patch` (covered in later lessons) or a dedicated patching tool like `patch-package`. These approaches create proper separate copies for your modifications. If you accidentally edited a hard-linked file, run `pnpm install --force` in affected projects to restore store-consistent copies.

### Pitfall 4: Deleting `node_modules` does not free store space

**Symptom:** You delete a project's `node_modules` folder expecting disk space to be reclaimed, but `df` shows almost no change.

**Explanation:** Deleting the `node_modules` directory removes those hard links, decrementing each inode's reference count. But the inode's data blocks are not freed until the count reaches zero — and the store still holds its hard link. The store is the last reference keeper.

**Fix:** This is actually correct behavior. If you want to reclaim disk space from packages you no longer use anywhere, run `pnpm store prune`. This removes store entries whose reference count has dropped to zero (no project links them). Only then are the data blocks freed.

### Pitfall 5: `pnpm store prune` removes packages you still need

**Symptom:** After pruning, a `pnpm install` in a project downloads packages you thought were cached.

**Explanation:** `pnpm store prune` removes entries not referenced by any installed `node_modules` on the machine. If you deleted a project's `node_modules` (or never ran `pnpm install` in it yet), the prune sees those packages as unreferenced and removes them.

**Fix:** `pnpm store prune` is safe to run after confirming all active projects have their `node_modules` installed. If you work on multiple machines or in CI, treat the store as ephemeral — it can always be repopulated from the registry on next install, just more slowly.

### Pitfall 6: Windows filesystem limitations

**Symptom:** On Windows, you observe lower performance gains or find that hard links do not always work as expected.

**Explanation:** Windows NTFS supports hard links, but historically there were limits on the number of hard links per file and some tools misbehave when traversing hard-linked structures. Additionally, Windows Developer Mode or appropriate permissions may be required in some configurations.

**Fix:** Ensure Developer Mode is enabled on Windows (required for symlink creation, which pnpm also uses for its layout). On CI Windows agents, check that pnpm has permission to create hard links. Consult current pnpm documentation for the most up-to-date Windows guidance, as this area has improved significantly across pnpm versions.

---

## Terms used

**Content-addressable store**
A storage system where each entry is located by the hash of its content rather than by a human-chosen name or path. Two identically-named files with different contents get different store addresses; two differently-named files with the same contents share one address.

**Hard link**
A directory entry that points to an existing filesystem inode. All hard links to the same inode share the same data blocks. Removing one link does not affect the others; data is freed only when the last link is removed.

**Inode**
The kernel data structure that tracks a file's metadata (size, permissions, timestamps) and the locations of its data blocks on disk. A file's content lives at an inode; directory entries (including hard links) are just names that point to inodes.

**Reflink (copy-on-write clone)**
A filesystem feature where a new "copy" of a file shares the same data blocks as the original. Blocks are only physically duplicated when one copy is written. Supported on Btrfs, APFS, and XFS with reflink support. More efficient than a full copy but requires explicit filesystem support.

**Virtual store**
The `node_modules/.pnpm` directory inside a pnpm project. It is a flat, deduplicated directory of all resolved packages, each hard-linked from the global store. The top-level `node_modules` contains only symlinks into the virtual store for directly declared dependencies.

**`pnpm store path`**
The CLI command that prints the absolute path of the global content-addressable store on the current machine.

**`pnpm store prune`**
The CLI command that removes store entries no longer referenced by any installed project, reclaiming disk space.

**Tarball cache / package cache**
The directory where pnpm caches downloaded `.tgz` tarballs from the registry. Distinct from the content-addressable store: the cache holds the raw download, the store holds the processed individual files.

**Link count**
The number of directory entries (hard links) pointing to a given inode. Visible in `ls -i` and `stat` output. A link count greater than 1 on a store file confirms it is shared with at least one `node_modules`.

**`pnpm add`**
The command to add a new dependency to a project. It resolves the package, populates the store if needed, and hard-links files into `node_modules`.

---

## Going deeper

### What to study next

**The symlinked `node_modules` layout (L04)** — Now that you understand how individual files get into `node_modules` (via hard links from the store), the next question is: what determines which packages appear at the top level of `node_modules` at all? npm and Yarn Classic hoist everything into a flat list, which causes a subtle but serious bug called phantom dependencies. pnpm uses a symlink tree backed by the virtual store to expose only what your `package.json` declares. L04 is where that layout is explained and where you will learn to diagnose phantom-dependency failures.

**The lockfile (L05)** — The store tells pnpm where to find files; the lockfile tells pnpm which exact file versions to use. Understanding the lockfile is what makes installs reproducible across machines and CI environments.

**Configuration (L06)** — If you need to change your store location (e.g., to a faster drive, or to ensure it shares a volume with your projects), `store-dir` in `.npmrc` is the setting to reach for. L06 covers the full pnpm configuration surface.

### One-line bridge to L04

Every file in `node_modules` arrives via a hard link from the store — but the *shape* of `node_modules` (which symlinks point where, and which packages are visible to your code) is a separate design decision, and it is pnpm's most opinionated one.
