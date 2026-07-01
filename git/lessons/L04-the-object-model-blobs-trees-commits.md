# The Object Model: Blobs, Trees, Commits, and the DAG
> **Git is a database**: every snapshot is a graph of immutable, content-addressed objects you can inspect with two commands.

**Tier:** Intermediate  ·  **Lesson handle:** Hand-walk a single commit with `git cat-file -p`: from the commit object to its tree, into subtrees, down to a blob — drawing the resulting blob/tree/commit graph on paper and explaining why content addressing makes the hash both the name and the integrity check.

---

## Intuition

Imagine a library where every book has no title on the spine. Instead, the library computes a fingerprint of the entire text and uses that fingerprint as the call number. Two books with identical content get the same call number and are stored once. A catalog card (the "commit") does not contain the books — it points to a shelf map (the "tree"), which in turn points to individual books (the "blobs"). The catalog card also lists a parent card number, so you can follow the chain backward through every edition of the collection.

That is Git's object store in one image. The `.git/objects/` directory is that library. The fingerprint algorithm is SHA-1 (with SHA-256 support arriving in modern versions — verify current docs for your Git release). Every object has a type, a size, a null byte, and its raw content hashed together to produce the 40-character hex name you see everywhere.

This is not metaphor. It is the literal implementation. Once you accept it, a dozen confusing Git behaviors become obvious:

- Why does `git status` feel instant even on large repos? It compares hashes, not bytes.
- Why do two branches that share history not duplicate files? Identical trees point to the same blobs.
- Why is a commit immutable? Changing anything changes the hash, which changes every descendant hash — the chain breaks.
- Why can Git detect corruption? Any bit flip produces a different hash; re-checking is trivial.

This rung is about cracking open `.git` and reading the raw objects yourself, so the above stops being belief and becomes direct observation.

---

## What's actually happening

### The four object types

Git has exactly four kinds of objects. Everything the version control system does is composed from these four.

**Blob**

A blob stores the raw content of a single file — nothing else. No filename, no permissions, no metadata. Just bytes. The header Git prepends before hashing is:

```
blob <byte-length>\0<content>
```

Because the filename is not stored in the blob, two files in different directories with identical content produce the same blob hash and share one stored object. This is automatic, free deduplication.

**Tree**

A tree is a directory listing. It contains zero or more entries, each of which records:

- a mode (file permissions in octal: `100644` for a regular file, `100755` for executable, `040000` for a subdirectory, `120000` for a symlink)
- an object type (blob or tree)
- a 40-character SHA hash
- a filename (just the basename, no path)

A tree entry pointing to another tree represents a subdirectory. This nesting can be arbitrarily deep. The entire working directory at any commit is captured by one root tree and its descendants.

**Commit**

A commit object records:

- the hash of the root tree it points to (exactly one)
- zero or more parent commit hashes (zero for the first commit, one for a normal commit, two or more for a merge commit)
- author name, email, and timestamp
- committer name, email, and timestamp (differs from author after a rebase or cherry-pick)
- the commit message

Nothing else. The commit does not store a diff. It does not store individual files. It points to one snapshot (the root tree) and one or more previous snapshots (parent commits). The diff you see in `git show` is computed on the fly by comparing the commit's tree to its parent's tree.

**Tag**

An annotated tag is a fourth object type: it records a target hash (usually a commit), the tagger identity and timestamp, and a tag message. Lightweight tags are not objects at all — they are just refs (plain files containing a hash), covered in the next rung. For this lesson, tags are a footnote; blobs, trees, and commits are the core.

### Content-addressed storage

Every object is stored under `.git/objects/` using its hash as the path. The first two hex characters become a subdirectory; the remaining 38 become the filename:

```
.git/objects/
  3b/
    18e512dba79e4c8300dd08aeb37f8e728b8dad   ← a blob
  8e/
    3b7dc4ee3cfb5c5b9e8c3b9a8e5a1f6d2c4b0a   ← a tree
  a1/
    4b9e5f3c2d8e7a6b4c1d9f8e3a2b7c6d5e4f3   ← a commit
```

Git computes the hash before storing, so it always knows whether the object already exists. Writing the same content twice is a no-op. This property — content determines identity — is what makes the entire system trustworthy and efficient simultaneously.

### The directed acyclic graph (DAG)

"DAG" stands for directed acyclic graph. "Directed" means every edge has a direction: commits point to their parents, not the other way. "Acyclic" means there are no cycles: you can never follow parent pointers and arrive back at the same commit. This is guaranteed by content addressing — a commit's hash depends on its parent's hash, so a cycle would require a commit to hash to itself, which is impossible.

The DAG is the history of your repository. Branches (covered in rung 3) are simply named pointers to one node in this graph. When you add a commit, you add one new node and advance the pointer; the old nodes are untouched.

```
A ← B ← C ← D (main)
              ↑
              feature (points to same D, or to a child of C)
```

Every node (commit) points to exactly one root tree, and from that root tree the entire snapshot is reachable through nested trees and blobs. The graph of objects for a single commit looks like this:

```
commit A1b2c3
  └─ tree  D4e5f6  (root)
       ├─ blob  G7h8i9  README.md
       ├─ blob  J0k1l2  main.py
       └─ tree  M3n4o5  src/
            ├─ blob  P6q7r8  src/app.py
            └─ blob  S9t0u1  src/utils.py
```

When you make a second commit that only edits `src/app.py`, Git creates a new blob for the changed file, a new tree for `src/` (pointing to the new blob and the unchanged `utils.py` blob), a new root tree (pointing to the new `src/` tree and the unchanged `README.md` and `main.py` blobs), and finally a new commit pointing to that new root tree. Everything unchanged is reused by hash. The second commit might create four new objects out of what looks like five files.

### The plumbing commands

Git's CLI has two layers. Porcelain commands (`git commit`, `git log`, `git status`) are the polished interface for humans. Plumbing commands are the low-level primitives the porcelain is built from. For object inspection, the essential plumbing commands are:

| Command | What it does |
|---|---|
| `git cat-file -t <hash>` | Print the type of an object (blob, tree, commit, tag) |
| `git cat-file -p <hash>` | Pretty-print the content of an object |
| `git ls-tree <hash>` | List a tree's entries (mode, type, hash, name) |
| `git ls-tree -r <hash>` | Recursively list all blobs reachable from a tree |
| `git rev-parse <ref>` | Resolve a ref or short hash to a full 40-char hash |
| `git hash-object <file>` | Compute (and optionally store) the hash of a file |

You will use `cat-file -p` and `ls-tree` almost exclusively in this lesson. They are stable, documented plumbing — safe to use in scripts and safe to rely on.

---

## The workflow (copy this)

Do this in any Git repository with at least one commit. A fresh `git init` with two or three files committed is ideal because the object graph will be small enough to hold in your head.

**Step 1 — find your starting commit hash**

```bash
git log --oneline -1
```

You will see something like:

```
a14b9e5 Add initial project files
```

The seven-character prefix is a short hash. Git accepts any unambiguous prefix; four or more characters usually suffice in small repos.

**Step 2 — inspect the commit object**

```bash
git cat-file -p a14b9e5
```

Output:

```
tree d4e5f68c3a9b1e2f4c5d6e7a8b9c0d1e2f3a4b5
parent 3b18e51d7c9a0f4e2b6d8c1a9e5b3d2c7f6a4e8
author Alice Example <alice@example.com> 1718000000 -0500
committer Alice Example <alice@example.com> 1718000000 -0500

Add initial project files
```

Write down the tree hash. If this is the very first commit, there is no parent line.

**Step 3 — inspect the root tree**

```bash
git cat-file -p d4e5f68c
```

Output (example):

```
100644 blob g7h8i9a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7 README.md
100644 blob j0k1l2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9 main.py
040000 tree m3n4o5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0d1e2 src
```

You can see three entries: two blobs (files) and one subtree (directory). Write down all three hashes.

**Step 4 — descend into the subtree**

```bash
git cat-file -p m3n4o5a6
```

Output:

```
100644 blob p6q7r8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c3d4e5 app.py
100644 blob s9t0u1a2b3c4d5e6f7a8b9b0c1d2e3f4a5b6c7d8 utils.py
```

**Step 5 — read a blob**

```bash
git cat-file -p p6q7r8a9
```

This prints the raw file content — the actual bytes of `src/app.py`. No metadata, no path, just the content.

**Step 6 — verify the type of anything**

```bash
git cat-file -t a14b9e5   # → commit
git cat-file -t d4e5f68c  # → tree
git cat-file -t p6q7r8a9  # → blob
```

**Step 7 — list all blobs in a tree recursively**

```bash
git ls-tree -r --name-only a14b9e5
```

Output:

```
README.md
main.py
src/app.py
src/utils.py
```

Notice that `git ls-tree -r` on a commit hash automatically resolves to its tree and recurses. This is a convenience; under the hood it is the same traversal you did manually above.

**Step 8 — resolve a branch name to a hash**

```bash
git rev-parse HEAD
git rev-parse main
```

These should produce the same 40-character hash if you are on `main`. This confirms that a branch name is just a pointer. More on that in rung 5.

**Step 9 — confirm deduplication**

Create two files with identical content and commit both:

```bash
echo "hello world" > a.txt
echo "hello world" > b.txt
git add a.txt b.txt
git commit -m "Two files, same content"
```

Now find both blob hashes:

```bash
git ls-tree HEAD
```

Look at the hashes for `a.txt` and `b.txt`. They are identical. Git stored one blob, not two.

---

## Produce the artifact

Draw this on paper or in a text diagram. Use your actual hashes, abbreviated to 7 characters for readability.

**Template:**

```
COMMIT  a14b9e5
  author:    <your name>
  message:   "Add initial project files"
  parent:    (none — first commit, or write the parent hash)
  └─ TREE  d4e5f68
        ├─ BLOB  g7h8i91  README.md
        ├─ BLOB  j0k1l2a  main.py
        └─ TREE  m3n4o5a  src/
              ├─ BLOB  p6q7r8a  app.py
              └─ BLOB  s9t0u1a  utils.py
```

Under each leaf blob, add a one-line note about what the file contains (first line of content, or just "config file", "entry point", etc.).

Then answer these three questions in writing, using your actual objects:

1. If you change one line in `src/app.py` and commit, which objects are new and which are reused? List each object type and whether it is new or reused.
2. What would happen to the commit hash if someone altered the author field after the fact? Why?
3. What does it mean that two branches can point to the same commit hash?

These are not rhetorical. Write the answers. The act of writing forces the model to become solid.

---

## Pitfalls

**Pitfall: confusing the tree entry name with the blob**

The filename lives in the tree entry, not in the blob. If you rename a file without changing its content, the blob hash is unchanged. A new tree object is created (because the tree's content changed — different filename), and a new commit is created (because its tree hash changed). The blob is reused. Many people find this surprising the first time.

Fix: whenever you think "file", split it into two questions — "what are the contents?" (blob) and "where does it live?" (tree entry). These are tracked separately.

**Pitfall: using short hashes in scripts**

Short hashes (7 characters) are convenient interactively but can become ambiguous as a repository grows. In scripts or CI, always use the full 40-character hash from `git rev-parse`.

Fix: `git rev-parse <ref>` always gives you the full hash. Use that.

**Pitfall: assuming `git show` displays stored diffs**

`git show <commit>` looks like it is printing a stored diff. It is not. It computes the diff on the fly by walking the tree of the commit and the tree of its parent, comparing blobs at each path. There is no patch stored anywhere in `.git/objects/`.

Fix: internalize "commits store snapshots; diffs are derived." When you need to inspect the actual stored object, use `cat-file -p`, not `show`.

**Pitfall: trying to edit an object**

Objects are immutable by design. You cannot reach into `.git/objects/` and change a blob. (Technically you can overwrite the file, but this corrupts the repository — the hash will no longer match the content, and `git fsck` will report an error.)

Fix: to change committed content, make a new commit. Every "rewrite history" operation (rebase, amend, filter-branch) creates new objects and updates refs to point to them. The old objects still exist until garbage collection runs.

**Pitfall: getting lost in partial hashes**

`git cat-file -p abc123` will fail if `abc123` is ambiguous (more than one object begins with those characters). It will also fail if you mistype a character.

Fix: copy hashes from command output rather than typing them. Use tab completion if your shell supports it (`git` tab-completes object hashes in bash and zsh with the git-completion scripts). When in doubt, pass more characters.

**Pitfall: forgetting that `git ls-tree` needs a tree-ish, not a file path**

`git ls-tree HEAD src/` works (it scopes the listing to the `src/` subtree). `git ls-tree HEAD -- src/app.py` does not give you the blob for a single file directly — use `git rev-parse HEAD:src/app.py` for that.

Fix: to get the hash of a specific file at a specific commit, use the colon syntax: `git rev-parse HEAD:path/to/file`. This resolves to the blob hash directly.

---

## Terms used

**Blob**
A Git object storing the raw byte content of a single file. Contains no filename, permissions, or metadata. Two files with identical content produce one blob.

**Tree**
A Git object representing a directory. Contains a list of entries, each pairing a mode, object type, hash, and single-component filename. Entries point to blobs (files) or other trees (subdirectories).

**Commit**
A Git object recording a snapshot: the hash of a root tree, zero or more parent commit hashes, author/committer identity and timestamps, and a message. Never stores diffs; always stores a pointer to a complete snapshot.

**Annotated tag**
A Git object wrapping another object (typically a commit) with a tagger identity, timestamp, and message. Distinguished from lightweight tags, which are refs, not objects.

**Content-addressed storage**
A storage scheme in which the identifier of an item is derived from its content (via hashing). Any change to content produces a different identifier. Git uses this for all four object types.

**SHA-1 / SHA-256**
The hash functions Git uses to produce object identifiers. SHA-1 produces a 40-character hex string; SHA-256 produces a 64-character hex string. Git is migrating toward SHA-256 for new repositories — check current documentation for support status in your version.

**DAG (directed acyclic graph)**
A graph where edges have direction and no cycles exist. Git's commit history forms a DAG: commits point to parents (directed), and a commit cannot be its own ancestor (acyclic). Content addressing enforces acyclicity automatically.

**Plumbing**
Git's low-level, stable command set designed for scripting and building higher-level tools. Examples: `cat-file`, `ls-tree`, `hash-object`, `update-index`. Contrasted with porcelain (user-facing) commands like `commit`, `log`, `status`.

**Porcelain**
Git's high-level, human-facing command set. Output format may change between Git versions; not designed for parsing in scripts. Examples: `git log`, `git status`, `git commit`.

**`git cat-file -p`**
Plumbing command that pretty-prints the content of any Git object given its hash. The `-p` flag selects human-readable output rather than raw bytes. `-t` prints only the type.

**`git ls-tree`**
Plumbing command that lists the entries of a tree object. With `-r`, recurses into subtrees. With `--name-only`, prints only filenames. Accepts any tree-ish (tree hash, commit hash, branch name, tag).

**`git rev-parse`**
Plumbing command that resolves any ref, symbolic ref, short hash, or revision expression to a full 40-character object hash.

**Mode**
The octal permission bits stored in a tree entry. `100644` = regular file, `100755` = executable file, `040000` = directory (tree), `120000` = symbolic link. Git does not store full Unix permissions; mode is a simplified subset.

**Deduplication**
The automatic property of content-addressed storage where identical content is stored once regardless of how many files or commits reference it. No explicit deduplication step is needed.

**`git fsck`**
A plumbing command that verifies the integrity of all objects in the repository by recomputing hashes and checking that all referenced objects exist. The go-to tool for diagnosing repository corruption.

---

## Going deeper

**Experiment: `git hash-object`**

```bash
echo "hello world" | git hash-object --stdin
```

This prints the hash Git would assign if you stored "hello world" as a blob — without actually storing it. Add `-w` to store it. This confirms that hashing happens outside any repository context; the algorithm is deterministic and public.

**Experiment: find the stored file on disk**

```bash
git cat-file -p HEAD:README.md > /tmp/readme-from-git.txt
diff README.md /tmp/readme-from-git.txt
```

No difference. The object store and the working directory agree exactly (assuming a clean working tree).

**Experiment: `git fsck --lost-found`**

After creating some commits and then resetting, run `git fsck --lost-found`. Objects that exist in the store but are not reachable from any ref appear in `.git/lost-found/`. This previews rung 8 — how the reflog and dangling objects make recovery possible.

**Read: pack files**

So far you have seen loose objects — one file per object in `.git/objects/`. Git also compresses many objects together into pack files (`.git/objects/pack/*.pack`) for network transfer and storage efficiency. Pack files do store delta-compressed representations, which is where diff-like storage finally appears — but only as an optimization, never as the model. The logical content of every object is still the full blob/tree/commit; the pack is an implementation detail. Running `git gc` triggers repacking. `git verify-pack -v .git/objects/pack/*.idx` shows you what is inside.

**Read: the index as a flat tree**

The index (staging area from rung 1) is essentially a flattened, sorted list of (path, blob hash, stat data) tuples — a proto-tree ready to be written as a tree object when you commit. `git ls-files --stage` shows the raw index. This is the bridge from the object model to everyday workflow, and it is the main topic of rung 5.

**Bridge to rung 5**

You now know what objects are and how they connect. Rung 5 answers: how does Git know which commit is current, how does it track branches as the graph grows, and what exactly is the index as a file on disk? The answer is refs — plain text files in `.git/refs/` — and the index internals. With objects and refs together, you have the complete static picture of a repository before any merging or rebasing enters the story.

---

*Build the diagram for one real commit in your current project. If you cannot explain every arrow, re-read the relevant section. The diagram is not decoration — it is the mental model.*
