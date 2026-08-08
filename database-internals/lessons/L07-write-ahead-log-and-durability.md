# The Write-Ahead Log and Durability

> **Log before you act**: a committed transaction is only as durable as the weakest link in the chain from WAL append to fsync to stable media — and that chain has more weak links than most engineers realize.

**Tier:** Advanced  ·  **Lesson handle:** A one-page durability brief diagramming a committed change from WAL append to fsync to lazy data-page write to checkpoint, stating the chosen commit mode, its data-loss window, and the latency it buys.

---

## Intuition

Picture a ship's navigator in the age of sail. Every course correction — "turned ten degrees to starboard at noon" — gets entered into a paper logbook and the logbook is sealed in a waterproof chest bolted to the hull before the helmsman actually spins the wheel. The act of writing it down and securing it is what makes the correction official. If the ship is later found wrecked and half-submerged, a salvage crew can open that chest, read the log entry by entry from the last known position, and reconstruct exactly where the ship was trying to go and what state it was in when disaster struck.

The ship's actual position at any moment is not written anywhere — it exists only as the physical reality of the hull's location, which could be lost to the sea. But the log of every maneuver is safe. From that log, you can replay the voyage.

This is write-ahead logging in a single image. The "ship's position" is the data page on disk — the messy, scattered, expensive-to-update actual record. The logbook is the WAL — a sequential append-only stream of "I am about to change this." The rule is absolute: the log entry goes to durable storage before the change is acknowledged. The data page can be written lazily later, whenever the engine finds it convenient. If a crash happens in between — log written, data page not yet updated — the salvage crew (the crash recovery process) opens the log and replays from the last known good position.

Everything that follows in this lesson is an elaboration of that single principle.

---

## What's actually happening

### The WAL rule: exactly what it says

Every database engine that promises durability enforces one invariant above all others: before a transaction's commit is acknowledged to the client, that transaction's log records must be appended to the write-ahead log and that log must be flushed to durable storage via `fsync` (or an equivalent).

"Durable storage" does not mean "written to the OS page cache." It means the bits have crossed the boundary from volatile memory into something that survives a power loss. This matters enormously and we will return to the many ways this guarantee can quietly break.

The log record for a change typically contains: the transaction ID, the table and page being modified, the before-image of the affected data (for undo), and the after-image of the affected data (for redo). Some engines log at the physical page level; others log logical operations. The details vary but the structure is always: enough information to reconstruct what happened, written before it happens.

### Why sequential writes are so much faster than random writes

To understand why WAL is transformative, you have to hold in your mind the fundamental cost asymmetry of storage.

A database under load might be accepting writes to hundreds of different tables, indexes, and rows simultaneously. Without WAL, committing each transaction would require finding the relevant data pages wherever they happen to live on disk — pages that are scattered across the storage surface — seeking to each one, writing it, and confirming it persisted. Each of those is a random write. On spinning disk, random writes are catastrophically expensive because the head has to physically travel to each location. On SSDs, random small writes are cheaper but still expensive relative to sequential I/O, and they consume write amplification budget on the flash cells.

The WAL collapses all of that. No matter how many different pages a transaction touches, the log record describing all those changes is a single sequential append to one file. The log is always written at the end; the write head never moves backwards. On spinning disk, sequential writes can be an order of magnitude faster than random writes. On SSDs the gap is smaller but still real.

The data pages themselves still have to be written eventually — you cannot serve reads forever from just the log — but they can be written lazily, in bulk, in background, at times the engine chooses. The engine buffers dirty pages in the buffer pool and flushes them during quiet periods, in large batches, in an order optimized for sequential I/O. This turns the worst-case write pattern (many small random writes at commit time) into a best-case write pattern (few large sequential writes in the background).

```mermaid
sequenceDiagram
    participant Client
    participant WAL as WAL (sequential log)
    participant Disk as Durable storage (fsync)
    participant Pool as Buffer pool (dirty pages)
    participant CP as Checkpoint

    Client->>WAL: append log record for change
    WAL->>Disk: fsync
    Disk-->>WAL: flush confirmed
    WAL-->>Client: commit acknowledged

    Note over Pool: data page modified in memory, marked dirty
    Note over Pool: dirty page held until its log record is durable

    CP->>Pool: periodically, flush dirty pages to data files
    Pool->>Disk: write data pages (background, batched)
    CP->>WAL: record checkpoint LSN
    Note over WAL: log before that LSN can now be truncated
```

*The commit boundary sits right after the WAL fsync — everything below that line in the diagram happens later, lazily, in the background.*

### Inside the WAL: sequence numbers and log records

Every record in the WAL is assigned a log sequence number (LSN) — a monotonically increasing identifier. LSNs are the clock of the database's internal history. Every dirty data page in the buffer pool carries the LSN of the most recent log record that modified it. When the engine flushes a dirty page to disk, it records which LSN that page is "current through." This bookkeeping is what makes crash recovery possible.

The WAL is not infinite. Engines periodically rotate and truncate old log segments once it is safe to do so — that is, once a checkpoint has confirmed that all data pages modified through a certain LSN have been flushed to disk.

### Crash recovery: replaying the log

When the database starts after a crash, it does not simply read the data files and assume they are correct. Data files may be in an indeterminate state: some pages flushed, others not, possibly mid-write. Instead, recovery follows a defined procedure.

**Finding the starting point.** Recovery does not replay the entire log from the beginning of time — that would be unacceptably slow. It uses the most recent checkpoint as its starting point. A checkpoint is a record written to the WAL that says "as of this moment, all dirty data pages up to LSN X have been flushed to stable storage." Everything before that checkpoint LSN is known to be reflected in the data files; only the log after the checkpoint needs to be replayed.

**The redo pass.** Starting from the checkpoint, recovery scans the log forward and re-applies every change described by every log record, even for pages that might already be up-to-date on disk. This is safe because writes are idempotent in this context — writing the same value twice is the same as writing it once. The result is that all committed changes are reflected in the data pages.

**The undo pass.** After redo, some data pages may reflect changes from transactions that were in-flight when the crash happened — transactions that never committed. These need to be rolled back. Recovery uses the before-images stored in the log records to undo those changes, leaving only committed state.

This redo-then-undo structure is sometimes called ARIES (Algorithm for Recovery and Isolation Exploiting Semantics), the influential paper that formalized it. The key insight is that you always redo first (to get all committed work), then undo (to remove uncommitted work). Trying to do these in a single pass would create dependency nightmares.

**What recovery cannot do.** If a transaction committed and its log records were flushed to durable storage, recovery will reconstruct it. If the log records were not yet flushed — because the engine acknowledged the commit without actually fsyncing the log — then recovery has no record of that transaction and it is permanently lost. This is not a failure of recovery; it is the consequence of a deliberate durability tradeoff.

### Checkpoints: the recovery-time dial

If you never checkpoint, crash recovery must replay the entire WAL from the beginning of time. For a busy database running for months, that could be hours of replay time. No production system is acceptable under those conditions.

Checkpoints bound recovery time by periodically flushing dirty pages to disk and recording the checkpoint LSN in the WAL. After a checkpoint completes, the engine knows it only needs to replay the WAL from the checkpoint LSN forward. If checkpoints happen every few minutes, the worst-case recovery time is the work done in those few minutes.

But checkpoints are not free. Flushing large numbers of dirty pages to disk all at once creates an I/O spike — a sudden surge of write activity that competes with ongoing queries. Checkpoint too aggressively and you create latency spikes and disrupt workloads. Checkpoint too infrequently and your recovery time grows.

Engines address this by spreading checkpoint work over time rather than doing it in one burst. Instead of a "stop the world and flush everything" checkpoint, the engine continuously flushes a trickle of dirty pages in the background, and the checkpoint record is written when that incremental work crosses the required threshold. This smooths the I/O profile but makes it harder to reason about exactly what state the data files are in at any moment.

The checkpoint frequency is usually tunable. Reducing it lowers the steady-state I/O cost of checkpointing but increases worst-case recovery time. Increasing it reduces recovery time but increases write I/O during normal operation. Neither extreme is right for all workloads; the tradeoff must be calibrated to the acceptable recovery time and the write I/O budget.

### The durability spectrum: a dial, not a switch

Most engineers treat durability as a binary — either your commit is durable or it is not. This is wrong. Durability is a spectrum, and every position on that spectrum represents a tradeoff between safety and latency.

**Synchronous commit.** At the safe end, the engine does exactly what the WAL rule requires: appends the log records, calls fsync, waits for fsync to return, and only then acknowledges the commit to the client. The commit is not acknowledged until the data is known to be on stable storage. Data loss on crash: zero (modulo the caveats about lying hardware below). Commit latency: includes the full cost of an fsync, which on typical storage is measured in milliseconds — slow compared to an in-memory operation. Every single transaction pays this cost independently.

**Group commit.** In the middle of the spectrum, the engine batches multiple concurrent transactions' log records together and issues a single fsync for the whole batch before acknowledging any of them. This amortizes the cost of one fsync across many transactions. If ten transactions commit in the same few-millisecond window, one fsync covers all of them, and each transaction pays one-tenth of the fsync latency instead of the full cost. Group commit is the dominant strategy in high-throughput OLTP systems because it dramatically improves throughput under concurrency without meaningfully changing the durability guarantee. Data loss on crash: still zero, because no commit is acknowledged before the fsync completes.

**Asynchronous commit.** At the other end, the engine acknowledges the commit immediately, before any fsync, and flushes the log to disk in the background at some configurable interval — say, every hundred milliseconds. Commit latency drops to essentially the cost of a memory write. But there is now a defined data-loss window: any transaction committed in the last hundred milliseconds before a crash may be lost, because its log records were never flushed. The database does not lose data silently and leave it in an inconsistent state — it simply loses the most recent committed work, and returns to a consistent state that is slightly in the past. This is appropriate for workloads where the performance gain is worth the data-loss window, such as certain analytics pipelines or systems where the same data exists in a durable upstream source and the database is a derived store.

The key discipline is to treat these as explicit choices, not defaults you stumbled into. You must state the commit mode, know its data-loss window, and know what you are trading for it.

### Where durability actually leaks

The WAL rule guarantees durability only if every layer in the storage stack honors the contract. In practice, multiple layers can silently break it.

**The OS page cache.** When an application calls `write()` on a file, the operating system does not necessarily write those bytes to disk. It buffers them in the OS page cache — an in-memory region the kernel manages. From the kernel's perspective, the write is "complete" once it is in the cache. If the machine loses power before the kernel flushes the cache to disk, the data is gone. This is why `fsync` exists: it forces the kernel to flush its buffer for a specific file to the underlying storage before returning. Without an explicit `fsync`, a returned `write()` call does not mean the data is on stable storage.

Some engineers know this and call fsync, and still have a problem.

**The disk write cache.** Modern storage devices — both spinning and flash — contain a volatile write buffer of their own. When the OS issues a write, the storage controller can acknowledge it as complete once the data is in its own internal buffer, before it has actually been committed to the stable storage medium. This is the "lying drive" problem. If power is lost while data is still in the drive's volatile buffer, the drive confirms it wrote data it actually lost. `fsync` is supposed to force a flush of this buffer too, by issuing a FLUSH CACHE command to the drive. Many consumer drives and some enterprise drives under certain configurations do not honor this correctly.

In production database deployments, storage devices should have either volatile write caches disabled, or battery-backed write caches (BBWC) that can survive a power loss long enough to flush to stable media. Without this, fsync calls return success on a lie.

**Virtualized storage.** In cloud environments, storage is frequently virtualized. The database calls fsync on the OS, the OS calls fsync on a virtual block device, and the virtual block device is backed by some distributed storage system. The durability guarantee is only as strong as the cloud provider's implementation of that chain. In practice, most major cloud providers' block storage services provide durable persistence, but the details matter and should be verified from documentation rather than assumed.

**Filesystems.** Some filesystems provide additional durability protection (metadata journaling, data journaling); others do not. Mounting a filesystem with `nobarrier` can disable write barrier semantics that fsync relies on. These are rarely the first thing an engineer checks, but they can silently break durability.

The conclusion is uncomfortable but important: "I call fsync" is a necessary but not sufficient condition for durability. You need the whole chain — OS fsync, storage FLUSH CACHE, physical or battery-backed stable media — to actually work. Verifying this in a real system requires tools that deliberately induce crash scenarios and confirm what survives.

### The WAL and the LSM memtable

If you have worked through rung 4, the LSM-tree's memtable should now make more sense through the lens of WAL. The memtable is an in-memory sorted buffer — fast to write but lost on a crash. An LSM engine with a naked memtable and no WAL would lose every write that had not yet been flushed to an SSTable. That is unacceptable.

LSM engines therefore maintain their own WAL to make the memtable durable. When a write arrives, it is appended to the WAL on disk, then applied to the memtable in memory. The WAL flush happens before the commit is acknowledged. If the engine crashes with data in the memtable that has not been flushed to an SSTable, recovery replays the WAL to reconstruct the memtable. Once a memtable is flushed to a durable SSTable, the corresponding WAL segment can be discarded — those writes are now represented on disk in a more permanent form.

The WAL is not unique to B-tree engines. It is the universal mechanism for making volatile in-memory writes durable, regardless of the on-disk structure.

### A note on replication and durability

A common mistake is to conflate replication with durability. They are related but distinct.

Synchronous replication extends the durability guarantee across machines: the primary does not acknowledge the commit until at least one replica has confirmed it received and persisted the change. If the primary crashes immediately after acknowledging, the replica has the data and becomes the new primary with no loss.

But synchronous replication adds commit latency — now the commit must round-trip to the replica and back before acknowledgment. In a geographically distributed system, this is the speed-of-light cost of the network path between primary and replica.

Asynchronous replication offers no durability guarantee beyond the primary's local storage. If the primary crashes before the replica receives the change, that change is lost even if the primary itself had a proper fsync. "We have a replica" is not a substitute for "we have synchronous commit."

Replication is a disaster recovery and availability mechanism. It belongs in the durability conversation, but it does not replace the local WAL guarantee; it extends it.

---

## The workflow (copy this)

Use this workflow whenever you are making a durability decision for a service that writes to a database.

**Step 1: State the acceptable data-loss window.**
Ask the stakeholder: if this database crashes right now, how much recently committed work is acceptable to lose? Zero? One second's worth? One minute's worth? Write it down as a number. "We cannot lose any committed order" and "we can replay the last few seconds from the upstream event stream" are both valid answers but lead to different commit mode choices.

**Step 2: State the latency budget.**
Ask: what is the maximum acceptable commit latency for this workload? If commits are happening under user-interactive conditions, the budget is likely tight — tens of milliseconds or less. If commits are happening in a background ingestion pipeline, the budget may be much looser.

**Step 3: Map the window and budget to a commit mode.**
Zero data-loss window → synchronous commit. Moderate throughput under concurrency → group commit (usually the default synchronous behavior with concurrency already providing grouping). Defined data-loss window acceptable and latency is the binding constraint → asynchronous commit with a configured flush interval that matches the acceptable window.

**Step 4: Verify the storage chain.**
Confirm: does the storage device honor fsync? If the database is on cloud block storage, check the provider's durability documentation. If it is on physical hardware, confirm the write cache configuration. If it is on a RAID controller, confirm whether write-back caching is battery-backed.

**Step 5: Understand the checkpoint configuration.**
Find out how frequently the engine checkpoints. Estimate the worst-case recovery time as the work done between checkpoints. Decide if that recovery time is acceptable for the service's availability requirements.

**Step 6: Draw the path from commit to stable storage.**
Sketch: WAL append → WAL fsync → commit acknowledged → (background) data page write → checkpoint. Label each arrow with what could go wrong. This sketch is your durability brief.

**Step 7: Test it.**
Kill the database process ungracefully (not a clean shutdown) while writes are in flight. Restart it. Confirm that committed transactions appear, that uncommitted transactions do not, and that the engine reports a successful recovery. Do this in a non-production environment before relying on the guarantee in production.

---

## Produce the artifact

Your artifact is a one-page durability brief. It should fit on a single document or whiteboard panel. Use the template below, filling in the bracketed fields for your specific system.

```
DURABILITY BRIEF — [Service Name] / [Database Engine]
=====================================================

WAL PATH DIAGRAM
----------------

  Client COMMIT
       |
       v
  WAL append (in-memory buffer)
       |
       v
  WAL fsync → [stable storage: describe here, e.g. "AWS EBS gp3, AZ-durable"]
       |
       v
  Commit acknowledged to client  ← DURABILITY BOUNDARY
       |
       v
  (Background) dirty data pages accumulate in buffer pool
       |
       v
  (Background) checkpoint: dirty pages flushed to data files
       |
       v
  WAL truncated up to checkpoint LSN


COMMIT MODE
-----------
  Mode chosen:         [synchronous / group commit / asynchronous]
  Data-loss window:    [zero / up to N ms / up to N s]
  Latency cost:        [qualitative: "full fsync per txn" / "amortized" / "memory-only"]
  Reasoning:           [why this mode is right for this workload]


CHECKPOINT CONFIGURATION
------------------------
  Checkpoint frequency:         [every N minutes / continuous / describe]
  Estimated worst-case recovery time:  [N minutes of log replay]
  I/O spike profile:            [describe whether smooth or bursty]


STORAGE CHAIN VERIFICATION
---------------------------
  OS fsync honored:             [yes / unverified / no — describe]
  Disk write cache:             [disabled / battery-backed / unknown]
  Virtualization layer:         [cloud provider + durability SLA / physical]
  Crash test performed:         [yes (date) / no]


KNOWN WEAKNESSES / OPEN QUESTIONS
-----------------------------------
  [List any unverified links in the chain or open risks]
```

Fill this out before you launch a service that takes writes. Revisit it when the storage configuration changes.

---

## Pitfalls

**Pitfall 1: Assuming a returned commit means durable when async flush is on.**
The tell: engineers enable asynchronous commit to reduce latency and then test durability by confirming the commit returns successfully — without inducing a crash. The commit returns successfully in both sync and async modes; that is not evidence of durability.
Fix: explicitly find and document your engine's commit-mode setting. Run a crash test with the mode enabled and confirm what survives. If the answer is "we use async commit and that's okay because the upstream event stream is the source of truth," write that down so the next engineer doesn't re-enable sync commit thinking they're being careful.

**Pitfall 2: Ignoring the disk write cache (the lying drive problem).**
The tell: the database is configured with synchronous commit and fsync enabled, but the storage device has its volatile write cache enabled and does not honor FLUSH CACHE commands. The database believes it is durable; it is not. This is especially common on consumer-grade SSDs used in development environments that then influence production configuration assumptions.
Fix: confirm the write cache configuration for every storage device in the durability chain. In cloud environments, rely on the provider's documented durability guarantees. In bare-metal environments, verify explicitly.

**Pitfall 3: Never checkpointing (the ever-growing recovery time).**
The tell: a database deployed with checkpointing disabled or set to an extremely infrequent interval. Everything feels fine until the first crash, at which point recovery takes hours because it must replay months of log. Or: log segments are never truncated, consuming unbounded disk space.
Fix: configure checkpoints at a frequency that bounds recovery time to something acceptable for the service (often five to fifteen minutes of log replay is a reasonable target). Monitor WAL disk usage as an early warning signal.

**Pitfall 4: Checkpointing too aggressively (I/O spikes).**
The tell: a database configured to checkpoint very frequently in an attempt to minimize recovery time, causing periodic I/O spikes that show up as latency outliers in query performance. The service's p99 latency is much worse than its p50 because every few minutes a checkpoint flush competes with queries for I/O bandwidth.
Fix: tune checkpoint frequency for a balance of recovery time and steady-state I/O. Use incremental or continuous checkpointing if the engine supports it. Monitor I/O patterns to correlate latency spikes with checkpoint events.

**Pitfall 5: Confusing the WAL with the binary log or replication log.**
The tell: engineers refer to "the log" without specifying which one, or assume the binary/statement log used for replication is the same mechanism as the crash-recovery WAL. In some engines they are closely related; in others they are entirely separate subsystems with different flush semantics. Disabling or misconfiguring one while relying on the guarantees of the other produces a system that is neither consistent nor replicating correctly.
Fix: for any engine you depend on, explicitly identify the WAL (used for crash recovery), the replication log (used to ship changes to replicas), and whether they share an implementation or are distinct. Verify the flush settings of each independently.

**Pitfall 6: Treating asynchronous replication as a durability guarantee.**
The tell: "we're not worried about data loss — we have a replica." The replica is configured with asynchronous replication. If the primary crashes, the replica is at most current as of its last received change, which could be seconds behind the primary at the moment of the crash. Any write committed on the primary after the last replicated change is lost.
Fix: if the requirement is zero data loss across machine failures, replication must be synchronous. Asynchronous replication provides availability (you can promote the replica) and read scalability, but not a zero-loss durability guarantee. Document which you have.

---

## Terms used

- **Write-ahead log (WAL):** A sequential, append-only log of change descriptions that is flushed to durable storage before a commit is acknowledged to the client. Data pages can then be written lazily in the background; the WAL is the record of intent that makes crash recovery possible.

- **fsync:** The system call that forces the operating system to flush its in-memory buffer for a file to the underlying storage device, and instructs the device to flush its own write cache to stable media. A returned `write()` without a subsequent `fsync` does not guarantee the data survived a power loss.

- **Durability:** The guarantee that once a transaction is committed, its changes survive a crash. Durability exists on a spectrum tied to commit mode and the integrity of the storage chain, not as a binary property.

- **Commit modes (synchronous / group / asynchronous):** Synchronous commit fsyncs the WAL before acknowledging the commit — zero data-loss window but highest commit latency. Group commit batches multiple transactions' log records into one fsync, amortizing latency across concurrent transactions with no data-loss window. Asynchronous commit acknowledges before fsyncing, achieving lowest latency at the cost of a defined data-loss window equal to the background flush interval.

- **Checkpoint:** A database operation that flushes dirty data pages from the buffer pool to their data files on disk and records the corresponding LSN in the WAL. After a checkpoint, crash recovery only needs to replay the WAL from that LSN forward, bounding worst-case recovery time.

- **Crash recovery:** The procedure executed on startup after an unclean shutdown. Recovery replays the WAL forward from the last checkpoint (redo pass) to apply committed changes to data pages, then rolls back changes from transactions that were in-flight at the time of the crash (undo pass).

- **Redo:** Re-applying logged after-images during crash recovery to bring data pages up to committed state. Safe to apply to pages that are already current; idempotent.

- **OS page cache:** The kernel's in-memory buffer for file I/O. Bytes written to a file via `write()` land here first; they are not on stable storage until `fsync` is called and returns successfully.

- **Disk write cache:** The storage device's own volatile buffer. A drive that acknowledges writes as complete while they are still in this buffer — without honoring FLUSH CACHE commands — lies about durability. Battery-backed caches (BBWC) survive power loss long enough to flush, making them safe for write-back caching.

- **Data-loss window:** The maximum span of recently committed work that could be lost in a crash under a relaxed durability mode. Under asynchronous commit with a 100ms flush interval, the data-loss window is up to 100ms of committed work. Under synchronous commit, the window is zero.

- **LSN (log sequence number):** A monotonically increasing identifier assigned to every WAL record. LSNs are the internal clock of the database's history, used to track which changes have been flushed and where recovery should start.

---

## Going deeper

**Read:**
- For your specific engine, find the documentation page for commit durability settings. In PostgreSQL, look for `synchronous_commit`. In MySQL/InnoDB, look for `innodb_flush_log_at_trx_commit`. Read what each value means, including the middle value — these settings are the direct implementation of the durability spectrum described here.
- The paper "ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging" by Mohan et al. is the foundational document for crash recovery. The introduction and algorithm overview are readable without the full formalism and will cement what you learned here.

**Practice:**
- Fill out the durability brief artifact for a real database you operate or have access to. If you do not know the answer to a field, track it down rather than leaving it blank. Unanswered fields are open risk.
- Run the crash test: start a load-generating process, kill the database with a hard process termination (not a graceful shutdown), restart it, and confirm exactly what survived. Compare what you expected to lose against what you actually lost.
- Find the checkpoint-related metrics your engine exposes (checkpoint frequency, pages flushed, WAL size). Graph them over a period of active writes and look for the correlation between checkpoint events and I/O or latency metrics.

**Bridge to rung 8:**
This lesson treated transactions as if they were sequential — one at a time, each committed before the next begins. Reality is the opposite: many transactions run concurrently, reading and writing overlapping data. The WAL makes each individual transaction's writes durable, but it says nothing about what one transaction can see of another's in-progress work. That is the problem of isolation. Rung 8 — MVCC and How Isolation Is Implemented — picks up exactly here: rather than locking rows to keep transactions from interfering, modern engines create new row versions on each write and give each transaction a snapshot of which versions were committed as of when it began. The WAL you just learned is the durability spine; MVCC is the concurrency spine built on top of it.
