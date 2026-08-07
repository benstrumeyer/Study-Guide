# Resilience & Failure Handling — Concepts (the route up)

1. **assume-failure-mindset** — Start here: treat every network call as a contract with chaos, not a guarantee, and build the reflex of asking "what happens when this fails" before you write the happy path.
2. **failure-taxonomy** — Learn to classify a failure along three axes — transient vs permanent, partial vs total, fail-fast vs silent — because the right response depends entirely on which kind you're facing.
3. **timeouts-and-deadline-propagation** — Put a hard ceiling on how long any call can wait, then carry that budget as a shrinking deadline through every hop of a multi-service call chain instead of letting each hop invent its own.
4. **idempotency** — Prove that repeating a write is as safe as doing it once — the precondition that must exist before any retry, redelivery, replay, or recovery mechanism is safe to bolt on.
5. **retries-with-backoff-and-jitter** — Turn "try again" into a written policy: exponential backoff spaces out attempts, jitter keeps clients from retrying in lockstep, and a retry budget caps how much retry traffic the system will tolerate.
6. **circuit-breakers** — Stop sending traffic to a dependency the moment it's clearly sick, so callers fail fast instead of piling up, and the dependency gets room to recover instead of being hammered further.
7. **bulkheads** — Give every dependency its own resource pool — connections, threads, queues — so one dependency's failure can't starve every other caller through shared fate.
8. **backpressure-and-load-shedding** — Flip the lens from "my dependency might fail" to "I might be the one that fails": push back on callers under load and shed what you can't handle before you fall over.
9. **graceful-degradation-and-fail-safe-vs-fail-open** — Every breaker, shed, and timeout hands control to a fallback — decide on purpose, and in writing, whether that fallback should fail safe (deny/restrict) or fail open (allow through) for each dependency.
10. **proving-resilience** — Stop assuming your breakers trip and your shedding works: inject real failure on purpose through chaos engineering and game days, and instrument the resilience mechanisms themselves so you can watch them fire.
11. **resilience-as-an-organizational-standard** — Finish at the top: move resilience from a pattern one engineer applies to a standard the org can't ship without — a paved-road default, a design-review gate, and a clear owner for every fail-safe/fail-open tradeoff.
