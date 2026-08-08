# L05 — Parallelization and Sharding: Buying Speed With Hardware

> **The speed you want is already sitting in your infrastructure**: once your suite is isolation-clean, running tests concurrently and splitting them across machines is the fastest legal way to shrink wall-clock time — but only if you do it in the right order and respect the overhead math.

**Tier:** Intermediate  ·  **Lesson handle:** A parallelization plan for one suite: the isolation work required to make it parallel-safe, a shard count justified against fixed overhead, a timing-based balancing approach, and a predicted new wall-clock time vs. serial.

---

## Intuition

Imagine a grocery store with twenty-four items in your cart and only one checkout lane open. Each item has to be scanned one after another by the same cashier. Now the manager opens four lanes. Same twenty-four items, same per-item scan time — but now four cashiers work simultaneously and the total wait drops to roughly a quarter.

That is parallelism. Four workers, same work, concurrent execution.

Now imagine the store has so many customers that four lanes aren't enough. They open a second store across the street. Half the customers go there. Each store runs independently, and at the end of the day the manager tallies receipts from both locations.

That is sharding. Disjoint populations, separate execution environments, results combined.

Both ideas compose: each of the two stores might also have four lanes open.

Here is the crucial detail the analogy hides: the grocery store works because each checkout lane has its own register, its own cash drawer, its own receipt tape. If all four lanes had to share one single cash drawer — reaching into the same till, waiting for each other to finish counting change — opening four lanes would produce chaos, not speed. Customers would block each other. Money would go missing. Totals wouldn't add up.

Your test suite is exactly the same. Parallelism and sharding buy you real speed only when each worker has its own isolated world to work in. The moment two workers share a database, write to the same temp file, or bind to the same port, you haven't sped up your suite — you have turned a slow, quiet, deterministic suite into a fast, loud, randomly-failing one.

That is why rung 3 (isolation) must precede rung 5 (parallelization). If you skip that order, parallelism becomes a flake amplifier rather than a speed multiplier. This lesson teaches you how to do both things in the right sequence and how to make the math work once you do.

---

## What's actually happening

### Two distinct mechanisms

**Parallelism** and **sharding** are related but not the same thing, and confusing them leads to broken plans.

Parallelism means running tests concurrently on a single machine. The machine has multiple CPU cores, and instead of running one test process at a time, you launch multiple worker processes — each handling a slice of the suite — and let the OS schedule them across cores. From the CI job's point of view, you are still running one job on one runner. The job just completes faster because work happens simultaneously.

The limit of parallelism is the machine. A four-core runner with four workers is fully utilized. A fifth worker would compete for CPU rather than getting a free core, and total time would stop decreasing (and might increase, due to context-switching overhead). Parallelism scales with cores, not infinitely.

Sharding means splitting the suite into disjoint subsets — shards — and running each shard in a separate CI job, typically on a separate runner. The jobs run in parallel at the pipeline level. A coordinator step waits for all shard jobs to report results, then aggregates: if any shard has a failure, the pipeline fails. From the machine's point of view, each shard job might be doing entirely serial work; the concurrency is at the infrastructure level.

The limit of sharding is infrastructure cost and fixed overhead (more on that shortly). You can shard across two machines, ten, or fifty — as long as you can provision the runners and accept the startup cost each one incurs.

They compose. A common pattern is to shard across several CI jobs and also enable parallel workers within each shard job. Each shard job uses, say, four parallel workers on a four-core runner, and you have eight shard jobs. Effective parallelism is thirty-two workers drawing from a pool of test work — while your local machine runs nothing.

### How workers get work

There are two models for assigning tests to workers.

The first is static assignment: before the run begins, you divide the test files (or test cases) into N equally-sized groups and permanently assign group K to worker K. Every worker knows its list before starting. This is simple but brittle — equal group size does not mean equal run time.

The second is dynamic assignment: workers pull from a shared work queue. A worker finishes a test, reports back to the coordinator, and gets assigned the next item. The coordinator knows the whole list and doles out work on demand. This naturally load-balances because fast tests get processed quickly and slow tests don't keep any single worker disproportionately busy.

Most modern test frameworks support some variant of dynamic assignment. The practical benefit is that you don't need perfect upfront knowledge of test timing to avoid a long pole — the queue-based model handles unequal test durations gracefully at runtime.

### Parallelism is a flake amplifier

This is the most important sentence in this lesson, so it gets its own section.

When you run tests serially — one after another, in a fixed order, on a single thread — many isolation defects hide. Consider a test that seeds a record into a shared database and never cleans it up. When another test runs later and happens to expect that record to be absent, it fails — but only when those two tests run in that specific order. In your daily serial run, they happen to be far enough apart in the file list that the first test's record ages out, or you always seed fresh data before the second test, or sheer luck means the second test never runs after the first in practice.

Introduce parallelism. Now both tests run at the same time. The first test seeds the record. The second test, running concurrently, finds it there and fails. Every single time. You didn't introduce a new bug. You revealed one that was already there. The parallel run just made it impossible to hide.

The same applies to:

- Hard-coded ports. Two workers both try to bind to port 3000. One fails with "address already in use."
- Shared temp files. Worker A writes to `/tmp/output.json`. Worker B reads `/tmp/output.json` and gets Worker A's data mid-write.
- Global mutable singletons. A module-level cache that one test populates and another test expects empty.
- Shared database rows. One test inserts a row and asserts a count of one. A concurrent test also inserts and the count is two.
- Time-dependent shared sequences. Two tests that depend on auto-incrementing IDs colliding in unexpected ways.

When you first enable parallelism and your suite explodes with flakes, this is not parallelism failing. This is parallelism doing its job: surfacing every isolation defect that was already in your suite. The correct response is not to disable parallelism. The correct response is to fix the defects it revealed.

### The standard cures for isolation under parallelism

Each worker must have its own isolated world. The phrase sounds abstract; here is what it means in practice.

**Per-worker databases or schemas.** Instead of all workers sharing one test database, each worker gets its own. The common pattern is to provision a separate schema per worker — Worker 1 runs against `test_worker_1`, Worker 2 against `test_worker_2`. Each schema is seeded independently. Workers never touch each other's data. Teardown drops the schema or truncates its tables without affecting peers.

**Unique temp directories.** Every temp file a test creates should live in a directory scoped to the worker. A common approach is to embed the worker ID or a random UUID in the directory path. Worker 1 writes to `/tmp/test-worker-1/run-abc/output.json`. Worker 2 writes to `/tmp/test-worker-2/run-def/output.json`. They never collide.

**Dynamically assigned ports.** Instead of hard-coding port 3000 in your test helper, ask the OS for an available port — bind to port 0, which causes the OS to assign an unused ephemeral port — and pass that port to the server under test. Each worker gets a different port automatically, with no coordination required.

```javascript
const server = net.createServer();
server.listen(0); // OS assigns a free ephemeral port
const { port } = server.address();
```

**No shared mutable globals.** Module-level state that persists across tests — caches, configuration singletons, connection pools seeded with test data — must be reset before each test or scoped to the test process. If a module caches a value on first access and your test expects an uncached state, parallel workers will race to initialize that cache in undefined order.

The overarching principle is: a worker should be able to run its entire assigned set of tests as if it were the only process in the world. Nothing it does should affect another worker. Nothing another worker does should affect it. This is the definition of hermetic execution extended from the individual test level to the worker level.

### Balancing: the long pole problem

Suppose you have one hundred test files and you want to shard across four CI jobs. The naive approach: assign twenty-five files to each shard. Sounds fair.

It isn't, because files are not equal. Some test files contain one five-millisecond unit test. Others contain twenty integration tests that each spin up a real server, run queries, and wait for async operations. A file with twenty heavy tests takes forty times as long as a file with one light test.

If you assign by file count, one shard gets unlucky. It ends up with the files containing all the slowest tests. That shard takes eight minutes while the other three finish in ninety seconds. Your total wall-clock time is eight minutes — not the two-minute average you hoped for. The three fast shards sit idle, their runners paid for but doing nothing useful, while the long pole shard determines your pipeline's total duration.

This is the long pole problem. Total pipeline time equals the duration of the slowest shard. Every minute of idle time in the fast shards is wasted.

The fix is to balance by timing data rather than by file count. Most CI frameworks support this: on each run, record how long each test or file took. Store that data (either in the CI system itself or in a file committed to the repo). On subsequent runs, use the historical timing data to partition tests so that each shard's projected total time is roughly equal.

The partition algorithm doesn't need to be perfect. Even a rough sort-and-distribute — sort test files by descending duration, then distribute in round-robin order so the slowest files land in different shards — produces much better balance than naive file-count splitting. The goal is that all shards finish within a few seconds of each other. When you achieve that, total wall-clock time equals one shard's duration, and you have eliminated idle time.

A related consequence: if you add a new test file and don't update timing data, it gets treated as a zero-duration file and may land in an arbitrary shard. Most frameworks handle this by placing unrecorded files in the shard with the current lowest projected time, which is a reasonable default. The important thing is that timing data stays fresh — regenerated on each run and either cached in the CI system or updated in the repo.

### The overhead trade: shards are not free

Here is where most engineers over-shard.

Every CI job pays a fixed startup cost before a single test runs. The runner must be provisioned (which can take seconds to a minute depending on the CI system). The job must check out your code. Dependencies must be installed. The project must compile or the interpreter must load. Only then does the first test execute.

Call this fixed overhead F. Call the total time to run all tests serially T. With S shards, each shard runs T/S worth of tests (assuming perfect balance). Total wall-clock time with sharding is:

```
wall_clock = F + T/S
```

As S increases, T/S decreases — each shard has less test work. But F is constant. At some point, T/S becomes small relative to F, and adding more shards makes almost no difference to wall-clock time because the run is dominated by startup overhead.

Worse: past a certain point, if your CI system has limited concurrency or if shards queue behind other work, adding more shards can actually increase wall-clock time, because shards now wait in a queue rather than starting immediately.

There is a sweet spot. If F is thirty seconds and your total test time T is ten minutes, two shards gives you five minutes and thirty seconds. Four shards gives you two minutes and thirty seconds. Eight shards gives you one minute and thirty seconds. Sixteen shards gives you one minute and seven seconds. The marginal benefit per added shard shrinks rapidly. Going from two to four shards saved three minutes. Going from eight to sixteen shards saved twenty-three seconds.

At some point — usually somewhere between four and sixteen shards for a reasonably-sized suite — the curve flattens and more shards cost more in overhead (and CI minutes billed) than they save in wall-clock time. That is the sweet spot. You need to measure F for your specific CI environment and compare it against T/S at various shard counts to find it.

The calculation also changes if your dependency installation is cached. If each shard job can restore from a cache, F shrinks substantially, and you can profitably shard further. Conversely, if your project has a long compilation step that can't be cached and must happen per-shard, F is large and the sweet spot shifts toward fewer shards.

### How parallelism and sharding compose in practice

A typical intermediate-level setup looks like this:

You determine that your suite takes twelve minutes serially. You have a CI system that supports up to eight concurrent jobs. Fixed overhead per job (with caching) is about forty seconds.

You decide to use four shards of four parallel workers each (four-core runners). Each shard runs three minutes of test work. With overhead, each shard job takes about three minutes and forty seconds. All four finish at roughly the same time. Total wall-clock: three minutes and forty seconds, down from twelve minutes.

Adding a fifth shard would give three minutes and twenty seconds per shard — but the improvement is twenty seconds, while you're now running five jobs instead of four. Depending on your CI billing model, that might not be worth it. The sweet spot here is likely four to five shards.

---

## The workflow (copy this)

Follow this sequence. Steps 1 through 3 are prerequisites. Steps 4 through 6 are the actual parallelization work. Don't skip to step 4 before completing 1 through 3 or you will amplify flakes instead of gaining speed.

**Step 1: Confirm isolation-clean.**
Before touching parallelism, verify your suite passes rung-3 checks. Run tests in random order multiple times. Run each test in isolation. Look for any test that fails when run alone but passes in suite, or vice versa. If you find order dependence, fix it before proceeding. Parallelism will surface every hidden isolation defect; finding them after you enable parallelism is much noisier than finding them beforehand.

**Step 2: Audit shared resources.**
Walk through your test helpers and fixtures. Identify every resource that is currently shared: the database, temp directories, in-process servers, module-level state. List them. For each, plan how you will scope it per-worker (per-worker schema, unique temp dir with worker ID, dynamic port assignment, reset-before-each for globals).

**Step 3: Implement per-worker isolation.**
Implement the isolation plan from step 2. Your test framework likely has hooks for this — a global setup that receives the worker ID or index and uses it to provision that worker's isolated resources, and a teardown that destroys them. Verify the suite still passes serially with these hooks active.

**Step 4: Decide: parallelism, sharding, or both.**
Measure your suite's serial runtime on a representative runner. Decide whether you need intra-machine parallelism (total runtime is moderate, machine has cores to spare), cross-machine sharding (runtime is long enough that one machine can't bring it into budget even with full parallelism), or both. Use the overhead math: estimate F for your CI system and compute the shard count sweet spot.

**Step 5: Gather timing data.**
Run the suite once with timing output enabled. Most frameworks can emit per-test or per-file timing in a structured format (JSON, XML, or their own file format). Save that file. This is the input to your balancing strategy.

**Step 6: Configure balanced shards.**
Set up your CI configuration to run N shard jobs. Point each shard at the timing data file and configure the framework to use it for partitioning. Assign each shard job a shard index (1 of N, 2 of N, etc.) via environment variables or framework flags. Verify that the timing data is cached and available to each shard job at startup — usually via CI cache restore.

**Step 7: Add a results-aggregation step.**
Configure a final step that waits for all shard jobs and marks the pipeline as failed if any shard reported a failure. Most CI platforms support this natively via job dependencies or matrix failure policies. Without this, a failure in shard 3 might not be visible at the pipeline level.

**Step 8: Measure and compare.**
Run the pipeline. Compare wall-clock time of each shard. If one shard is significantly slower than others, inspect the timing data partition — the long-pole shard is getting disproportionately heavy tests, likely because the timing data is stale or the initial partition was uneven. Re-run with fresh timing data, or adjust the balancing algorithm.

**Step 9: Tune shard count against overhead.**
If the sweet spot estimate from step 4 was rough, validate it empirically. Compare wall-clock time at your chosen shard count against one fewer and one more shard. If the next shard adds less than a few seconds to total time but costs a full CI job, the current count is probably at or past the sweet spot.

---

## Produce the artifact

The handle for this lesson is a parallelization plan. Fill this out for your suite before making any configuration changes. It forces you to articulate the isolation work required, justify your shard count, and commit to a predicted outcome you can verify.

```markdown
# Parallelization Plan — [Suite Name]

## Current state
- Serial wall-clock time (measured on CI runner): _____ min
- Runner type / core count: _____
- CI system / max concurrent jobs available: _____
- Estimated fixed overhead per job (with cache): _____ sec

## Isolation audit

| Shared resource | Current sharing behavior | Per-worker isolation plan |
|---|---|---|
| Database | [e.g., single shared test DB] | [e.g., per-worker schema, provisioned in global setup by worker index] |
| Temp files | [e.g., hard-coded /tmp/test-output.json] | [e.g., /tmp/test-{WORKER_ID}/output.json] |
| Port bindings | [e.g., hard-coded :3000] | [e.g., dynamic assignment via OS port 0] |
| Module-level state | [e.g., singleton cache, reset only in teardown] | [e.g., reset before each test] |
| [add rows as needed] | | |

## Isolation work required before enabling parallelism
1. [Task]
2. [Task]
3. [Task]

## Parallelism decision
- [ ] Intra-machine parallelism only (worker count = core count = _____)
- [ ] Cross-machine sharding only (shard count = _____)
- [ ] Both (shard count = _____, workers per shard = _____)

## Shard count justification (overhead math)
- Total serial test time T: _____ min
- Fixed overhead per shard F: _____ sec
- Projected wall-clock at S shards: F + T/S
  - S=2: _____ min _____ sec
  - S=4: _____ min _____ sec
  - S=8: _____ min _____ sec
  - Sweet spot estimate: S = _____

## Balancing approach
- Timing data source: [e.g., framework's --json output, committed as test-timings.json]
- Partition algorithm: [e.g., sort by descending duration, round-robin distribute]
- Timing data refresh: [e.g., cached per-branch in CI, regenerated on cache miss]

## Predicted outcome
- Expected wall-clock time after change: _____ min (was _____ min)
- Speedup ratio: _____x
- Verification: run pipeline [N] times and compare median shard durations

## Risks / open questions
- [e.g., are there any tests that cannot be parallelized due to external resource constraints?]
- [e.g., is timing data available on first run before any cache exists?]
```

---

## Pitfalls

**Pitfall 1: Parallelizing a suite that isn't isolation-clean.**
The tell: enabling parallel workers causes a flood of test failures that didn't exist in serial runs — port conflicts, missing database rows, unexpected null values, assertion mismatches that look like data corruption. The failures are intermittent and vary by worker count and run order.
Fix: do the isolation audit before touching parallelism. Run tests in random order serially first. Fix every failure you find. Only then enable concurrent workers. The failures parallelism reveals are real defects; don't try to work around them with retries or ordering locks.

**Pitfall 2: Hard-coded ports and paths under parallel workers.**
The tell: "address already in use" errors, file-not-found errors referencing a path another worker just deleted, or assertion failures where one test's output file contains another test's data.
Fix: never hard-code ports in test helpers. Bind to port 0 and capture the assigned port. Never use fixed paths for temp files. Use a worker-scoped directory — `os.tmpdir() + '/worker-' + workerId + '/' + testId` or equivalent — and clean it up in teardown.

**Pitfall 3: Balancing by file count rather than timing data.**
The tell: the pipeline finishes much later than your shard count predicts. Inspecting shard durations shows one shard taking three or four times as long as the others. Other shard jobs finished long ago and the runner is idle.
Fix: generate and persist timing data on every run. Configure your framework's shard partitioner to use that data. If the framework doesn't support this natively, sort files by descending historical duration and distribute in round-robin order before assigning to shards.

**Pitfall 4: Over-sharding past the overhead sweet spot.**
The tell: you increased shard count from eight to sixteen and total wall-clock time stayed the same or got slightly worse. CI minutes billed doubled. Each shard's test duration dropped to under a minute, but job startup and cache restore takes forty-five seconds.
Fix: measure F (fixed overhead per shard) on your actual CI system. Compute the curve for your T and pick the shard count where marginal benefit drops below a threshold you care about. More shards is not always faster; past the sweet spot it is just more expensive.

**Pitfall 5: Shared database across parallel workers.**
The tell: tests that involve counting rows or asserting uniqueness fail intermittently under parallelism. Two workers inserting different records end up in each other's counts. Alternatively, one worker's cleanup deletes rows another worker is reading.
Fix: the correct granularity is one database or schema per worker, not per test. Provision the per-worker schema in your framework's global worker setup hook, seed it there, and drop or truncate it in the global worker teardown. Tests within a worker can share that schema safely as long as they individually clean up what they individually created.

**Pitfall 6: Assuming linear speedup.**
The tell: you have four cores, you enable four workers, you expect 4x speedup. Actual speedup is 2.1x. You conclude parallelism is broken.
Fix: linear speedup is the theoretical maximum, achievable only when tests have zero startup overhead, zero coordination overhead, and perfect load balance. In practice, expect something between 1.5x and 3.5x for four workers, depending on test characteristics. The overhead trade and long-pole effects always eat some of the theoretical gain. Measure actual wall-clock, compare to the model prediction, and investigate the largest gap (usually: imbalance, or a slow global setup running once per worker).

---

## Terms used

- **Parallelism**: Running multiple tests concurrently on one machine's cores, typically via worker processes. Scales with core count; limited by a single machine.

- **Sharding**: Splitting a suite into disjoint slices run across multiple CI jobs or machines, with results combined at the end. Scales with infrastructure; each shard pays fixed overhead.

- **Worker**: A process running a slice of tests in parallel on a single machine. Needs its own isolated resources — database/schema, temp directory, dynamically assigned ports — to avoid contention with peer workers.

- **Flake amplifier**: The property that parallelism surfaces isolation defects a serial run hid, because tests now run concurrently and contend for shared resources. Parallelism reveals pre-existing bugs; it does not create new ones.

- **Long pole**: The single shard that finishes last and determines total pipeline wall-clock time regardless of how quickly the other shards finish. The goal of shard balancing is to eliminate the long pole.

- **Shard balancing**: Distributing tests across shards by historical timing data so all shards finish at roughly the same time, rather than distributing by file count.

- **Fixed overhead (F)**: The startup cost each shard job pays before running a single test — runner provisioning, code checkout, dependency install, build. The reason adding more shards eventually stops helping and may hurt.

- **Wall-clock time**: The elapsed real time from when the pipeline starts to when it finishes, as experienced by a developer waiting for a result. The metric parallelism and sharding directly reduce.

- **Hermetic test**: A test whose result depends only on its own explicit inputs, not on the surrounding world. Hermetic execution at the worker level means a worker can run its entire test slice as if it were the only process running.

- **Isolation**: Designing each test (and each worker) to set up its own world and tear it down, leaving no residue that could affect concurrent or subsequent tests.

- **Shared state / leaked state**: Data or globals left behind by one test (or worker) that affect another. The root cause of nearly every failure that appears when parallelism is first enabled.

- **Dynamic port assignment**: Binding a server to port 0, which causes the OS to assign an unused ephemeral port. The correct way to make test servers parallel-safe without coordinating port assignments.

- **Suite runtime**: Total wall-clock time the test suite takes. The metric this lesson is dedicated to reducing.

- **Runtime budget**: A defended target for how long the suite may take. Parallelization and sharding are the primary mechanical tools for defending a budget as a suite grows.

- **Determinism**: A test gives the same result every time for the same code. Parallelism demands that each worker's tests are deterministic in isolation from each other, not just in serial.

---

## Going deeper

**Read:**
- Your test framework's documentation on parallel worker configuration — specifically, the global worker setup and teardown hooks where per-worker isolation (schema, temp dir, port) should be provisioned.
- Your CI platform's documentation on matrix jobs or dynamic job splitting. Understanding how the CI system starts each shard job, what caching is available, and how job results are aggregated is prerequisite to tuning shard count and overhead.

**Practice:**
- Instrument one suite with per-file timing output. Export the timing file. Write a small script that simulates assigning files to N shards by count versus by round-robin-on-sorted-duration, and compare the predicted long-pole durations. The difference between the two strategies is often dramatic.
- Enable two workers locally on a suite you own. If anything breaks, treat each failure as an isolation audit item. Track down the shared resource it reveals and implement the per-worker scoping fix. Repeat until the two-worker run is green.
- Measure F empirically on your CI system. Trigger a pipeline job that does everything except run tests (install, build, no test command) and time it. That is your F. Plug it into the overhead curve to validate your shard count.

**Bridge to rung 6:**
Parallelism and sharding give you the same test results faster by running the full suite more efficiently. Rung 6 — test selection and affected tests — asks a different question: instead of running the suite faster, can we run fewer tests by reasoning about which ones a given change can even affect? A change to a utility used in three test files doesn't need to trigger all eight hundred test files. Selection is conceptually orthogonal to sharding: once you have a selected subset, you can still shard and parallelize that subset for additional speed. But selection introduces its own risk — the risk of missing a test that should have run — and requires a different mental model: dependency graphs, transitive relationships, and the concept of soundness. That is rung 6's work.
