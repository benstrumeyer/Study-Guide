# Rung 8 — Message Passing: Actors and CSP

> **The safest shared state is the state you don't share**: give mutable data one owner, reachable only by messages, and data races become structurally impossible — but a new class of problems moves in to take their place.

**Tier:** Advanced  ·  **Lesson handle:** A shared bank-balance scenario redesigned from a lock to a single owner (actor or channel-guarded goroutine) reached via messages: the request/reply message protocol written out, plus one new concern (backpressure, ordering, or mailbox growth) and how to address it.

---

## Intuition

Picture a busy accounting office at a bank. Under the old regime — the one Rungs 5 and 6 were about — the ledger sat on a table in the middle of the room, and any teller could walk over and write on it whenever they needed to. To prevent them from scribbling on top of each other you put a padlock on the ledger. Now only one teller holds the book at a time. That worked, but the padlock introduced its own disasters: tellers waiting in line, deadlocks when two tellers each grabbed half the equipment they needed, the constant danger of someone holding the lock for too long.

The insight behind message passing is simple and radical: **what if only one accountant were ever allowed to touch the ledger at all?** Not because of a lock — because it is physically inside their office. No one else has access. If you need a balance checked or a withdrawal processed, you slide a note under the door. The accountant reads it, does the work, and slides a reply back under the door. Two hands never touch the same page at the same time, not because we forbid it with a lock but because the architecture makes it geometrically impossible.

That is the actor model in a sentence. The channel-based CSP model (the style Go uses) is a slight variation: rather than each actor having a private in-tray, you have labeled mail slots in the wall — channels — and anyone who knows the channel address can push a note in. The accountant sits on the other side, pulling notes out one at a time.

Both models share the same core move: **stop handing out shared references to mutable data. Instead, hand out addresses you can send messages to.** The hard problem of coordinating mutation collapses into the easier-to-reason-about problem of passing values around. Not trivial — new hard problems arise — but the old ones (data races, lock inversion, priority inversion) simply stop being possible.

---

## What's Actually Happening

### The slogan and why it works

Rob Pike popularized the phrase: *"Don't communicate by sharing memory; share memory by communicating."* It sounds like wordplay, but it describes a real architectural inversion.

In the shared-memory model you have one piece of data and many threads that hold references to it. To read or write safely those threads must coordinate — via locks, atomics, or other mechanisms. The data is the fixed point; the coordination is the moving part.

In the message-passing model you flip this. There is still one authoritative version of the data, but it lives in exactly one place — inside a single actor or on one side of a channel — and it never moves. What moves are *values* (immutable snapshots, requests, replies). The single owner processes those values one at a time and updates its private state. Because only one entity ever mutates the state, and it processes messages sequentially, there is no window in which two threads can observe a partially-updated value. The data race — defined as two threads accessing shared memory with at least one write and no synchronization — **cannot happen by construction**. There is nothing to synchronize because there is nothing shared.

This is not magic. You are not eliminating concurrency. You are concentrating mutable state into a single-threaded bottleneck and then communicating with that bottleneck across a well-defined boundary. The concurrency happens in the senders and receivers, not inside the owner.

---

### The actor model

An actor is the smallest unit of concurrent computation in this paradigm. It has three things:

1. **Private state** — data that lives inside the actor and is completely invisible to the outside world. No other actor holds a reference to it. There is no `actor.balance` you can read; there is only the actor's response to a message asking for the balance.
2. **A mailbox** — an ordered queue of incoming messages. The runtime delivers messages here; the actor processes them at its own pace.
3. **A behavior** — the code that runs for each message. When processing a message, an actor can: update its private state, send messages to other actors (including itself), and spawn new child actors. It does exactly one of those things (or all three, in whatever combination) and then moves on to the next message.

The critical constraint is that **an actor processes one message at a time, from start to finish, before touching the next one**. This is the same run-to-completion guarantee the event loop gave us back in Rung 3, but applied to a single stateful entity. The actor is internally single-threaded. No locks needed inside the actor because the actor itself is the serialization point.

Erlang (and its descendant Elixir) built an entire ecosystem on this model. The Erlang VM (BEAM) runs millions of lightweight actor processes concurrently, each with its own heap — so garbage collection for one actor does not stop the world for others. Akka brought a similar model to the JVM. The key insight in the Erlang tradition is **"let it crash"**: rather than defensive error handling inside every actor, you write the happy path and attach a *supervisor* — a parent actor whose job is to restart failed children according to a policy. This turns error handling from a per-operation concern into a topological one: you design a supervision tree rather than writing try/catch everywhere.

---

### CSP and Go's channels

Communicating Sequential Processes is a formal model from Tony Hoare (1978) in which independent sequential processes communicate by synchronizing on shared channels. The key difference from the actor model is where the communication mechanism lives: in CSP, the channel is a first-class value that exists independent of any particular process. You can pass a channel around, return it from a function, store it in a struct. Processes don't have addresses; channels do.

Go's implementation is the most widely used concrete embodiment. A goroutine is an extremely cheap user-space task — the Go runtime multiplexes thousands or millions of goroutines onto a small thread pool, growing and shrinking stack space as needed. The overhead of spawning a goroutine is small enough that it is idiomatic to spawn one for each incoming request, each background task, each fan-out branch.

A channel in Go is typed: `chan int`, `chan BankRequest`. Sending and receiving block by default (the *rendezvous* — sender and receiver must meet). This backpressure is built-in: a sender cannot race ahead of a receiver.

```go
// Unbuffered channel — sender blocks until receiver is ready
ch := make(chan BankRequest)

// Buffered channel — sender can proceed up to capacity before blocking
ch := make(chan BankRequest, 100)
```

The `select` statement lets a goroutine wait on multiple channels simultaneously, taking whichever is ready first — like a non-blocking poll across several mailboxes at once:

```go
select {
case req := <-depositCh:
    // handle deposit
case req := <-withdrawCh:
    // handle withdrawal
case <-done:
    // shutdown signal received
}
```

The single-owner pattern in Go looks like this: one goroutine owns a piece of state and loops on `select`, the only entity that ever reads or writes that state. Everyone else sends requests on channels and waits for reply channels. The owned state never escapes the goroutine.

```mermaid
sequenceDiagram
    participant C as Caller
    participant O as Account owner goroutine
    C->>O: Deposit request, amount 500, replyCh
    O->>O: balance += 500
    O-->>C: Response, newBalance on replyCh
    C->>O: Withdraw request, amount 200, replyCh
    O->>O: balance -= 200
    O-->>C: Response, newBalance on replyCh
```

*Every access to `balance` funnels through the owner goroutine, so no two callers ever touch the same memory.*

---

### Actors vs CSP: the practical differences

Both models eliminate data races via ownership. The texture of using them differs:

| Dimension | Actor model | CSP / channels |
|---|---|---|
| Communication target | Actor identity / address | Named channel (first-class value) |
| Flow control | Mailbox size / supervision | Channel blocking / buffering |
| Failure model | Supervision trees ("let it crash") | Explicit error values; goroutine panic |
| Concurrency unit cost | Very cheap (BEAM), moderate (JVM actors) | Very cheap (goroutines) |
| Ordering guarantee | Per-actor FIFO from each sender | Channel is FIFO; no cross-channel order |

In practice the models blend: many Go programs look actor-like (one goroutine owning state, channels as its mailbox), and many actor systems have channels as internal primitives.

---

### The honesty: message passing moves the problems, it doesn't delete them

This is the lesson's most important section, because the marketing around message-passing and actors tends to oversell the elimination of concurrency hazards. Let's be precise about what you gain and what you merely trade.

**What you genuinely eliminate:**

Data races (as defined in Rung 5) become architecturally impossible. Two goroutines cannot race on a variable they cannot both see. This is a real and significant win — data races are among the hardest bugs to reproduce and diagnose.

**What you move but don't eliminate:**

**1. Race conditions in message ordering.** A race condition is any situation where the correctness of a program depends on the timing or ordering of events. Message passing does not eliminate timing dependence — it just expresses it differently. If actor A sends "deposit $100" and actor B sends "withdraw $100" at nearly the same time, which message arrives first determines the final balance. That is a race condition. It is not a data race (no shared memory involved), but the outcome is still non-deterministic in the face of concurrent senders. Your protocol design must account for this or explicitly accept it.

**2. Backpressure and the fast-producer / slow-consumer problem.** If a sender produces messages faster than the receiver processes them, the messages accumulate somewhere. With an unbounded mailbox or channel buffer, that "somewhere" is heap memory. Given enough time and a large enough gap in throughput, the process runs out of memory and dies — or, worse, slows to a crawl as the garbage collector fights to keep up. This is a real production failure mode in actor systems. The options are:

- **Block the sender** (bounded buffer, rendezvous channel): backpressure propagates upstream naturally. The sender slows down when the receiver is overwhelmed. This is usually the right default but requires that the whole pipeline can tolerate the pause.
- **Buffer up to a limit, then signal the sender**: the sender must handle the "mailbox full" response and decide whether to retry, drop, or circuit-break.
- **Drop messages**: only appropriate when messages are advisory, not state-changing (e.g., metrics, heartbeats). Never appropriate for financial transactions.

Choosing the wrong policy is a common source of hard-to-reproduce production failures — everything looks fine under low load, and then traffic spikes reveal an unbounded queue that grows until memory is exhausted.

**3. Unbounded mailbox growth as a silent memory leak.** Related to the above, but worth naming separately: many actor frameworks default to unbounded mailboxes because it simplifies the API (senders never block). This is a footgun. Any sustained imbalance between send rate and process rate will accumulate in the mailbox. In a long-running system this is memory that never gets freed.

**4. Deadlocks are still possible.** The actor model does not eliminate deadlock; it changes where deadlock lives. In the lock-based world, deadlock happens when two threads each hold a lock the other needs. In the actor world, deadlock happens when actor A is blocked waiting for a reply from actor B, which is blocked waiting for a reply from actor A. Request/reply cycles are the main vector. The fix is the same class of solution: avoid synchronous back-and-forth in a cycle; prefer one-way messages where possible; use timeouts on all blocking receives.

**5. Goroutine and actor leaks ("fire and forget").** Spawning a goroutine or actor is cheap. Forgetting that it exists is easy. A goroutine that is blocked on a channel receive with no sender will live forever, consuming stack memory. A thousand such goroutines accumulate silently. The standard Go idiom of `go func() { ... }()` — fire and forget — is a footgun precisely because the goroutine has no structured lifetime. This is the key motivation for Rung 9's subject: structured concurrency ensures every task has an owner and a defined lifetime. It is worth noting here as a preview: message passing is great for *what* concurrent work does, but it says nothing about *when* it stops.

---

### Bounded vs unbounded channels: the backpressure decision

Making the backpressure decision explicit is one of the most important design acts when adopting message passing. The spectrum:

**Rendezvous (unbuffered, synchronous):** sender and receiver must both be ready before the transfer happens. Zero buffering. Maximum backpressure. Simple to reason about — the message was received before the sender continues. Cost: the sender waits, which can cascade latency through a system if the receiver is slow.

**Bounded buffer:** channel holds up to N messages. Sender can proceed up to N messages ahead of receiver before blocking. Decouples bursts. Requires choosing N thoughtfully: too small and you get unnecessary blocking; too large and you obscure backpressure problems. A buffer size is a hypothesis about acceptable burst depth; treat it as a parameter that should be observable and tunable.

**Unbounded buffer:** sender never blocks on a full channel. Hides backpressure. Appropriate only when you have a strong architectural guarantee that the producer rate is bounded or the consumer rate is always sufficient. In practice this is rarely provable at design time. Prefer bounded buffers with explicit overflow behavior.

---

## The Workflow (copy this)

Use this four-step process whenever you are refactoring shared mutable state toward message passing.

**Step 1 — Identify the contested state.**
Find the data that multiple concurrent tasks read and write. The signal is: "we put a lock around this" or "this caused a data race." The bank balance, the user session, the in-memory cache. Name it concretely.

**Step 2 — Designate a single owner.**
Decide which goroutine, actor, or process is the one and only entity allowed to read and write that state. Everything else becomes a sender. In Go this is typically a goroutine that owns a struct and loops on `select`. In an actor system this is the actor that holds the state in its private fields.

**Step 3 — Design the message protocol.**
Write out the full set of messages the owner accepts. For each message define:
- The message type and its fields
- Whether it requires a reply (request/response) or is one-way (fire-and-forget)
- The reply type and its fields if applicable
- What the owner does to its state in response

Be explicit. The protocol is the API surface of the owner. Vague protocols produce vague bugs.

**Step 4 — Choose the backpressure policy.**
For each channel or mailbox leading into the owner, decide: rendezvous, bounded buffer (pick a size), or (rarely) unbounded. Document the reasoning. If you choose bounded, also decide: what happens when the buffer is full — block, drop with a log, or return an error to the sender?

Revisit step 4 under load. The buffer size you chose at design time is a guess; instrument the queue depth and treat sustained full-queue events as a signal to either increase capacity or fix the throughput imbalance.

---

## Produce the Artifact

Below is the canonical artifact for this rung: a bank-balance owner redesigned from a shared variable protected by a mutex to a single-owner goroutine reached via messages. This is the Go channel idiom; the same pattern maps directly to an actor in any actor framework.

```
=== BANK BALANCE OWNER: MESSAGE PROTOCOL ===

Contested state (Step 1):
  balance int  // single account balance, previously protected by sync.Mutex

Single owner (Step 2):
  goroutine: func runAccount(depositCh, withdrawCh <-chan Request, done <-chan struct{})
  Only this goroutine reads or writes balance.
  All callers interact exclusively through channels.

Message protocol (Step 3):
  Request struct {
      Amount  int
      ReplyCh chan<- Response   // caller-provided reply channel
  }

  Response struct {
      NewBalance int
      Err        error          // e.g., "insufficient funds"
  }

  Supported messages:
    Deposit:   depositCh <- Request{Amount: 500, ReplyCh: replyCh}
               Reply: Response{NewBalance: <updated>, Err: nil}

    Withdraw:  withdrawCh <- Request{Amount: 200, ReplyCh: replyCh}
               Reply: Response{NewBalance: <updated>, Err: nil}
                   or Response{Err: ErrInsufficientFunds}

Owner loop (pseudocode):
  balance := 0
  for {
      select {
      case req := <-depositCh:
          balance += req.Amount
          req.ReplyCh <- Response{NewBalance: balance}

      case req := <-withdrawCh:
          if req.Amount > balance {
              req.ReplyCh <- Response{Err: ErrInsufficientFunds}
          } else {
              balance -= req.Amount
              req.ReplyCh <- Response{NewBalance: balance}
          }

      case <-done:
          return   // owner shuts down cleanly
      }
  }

=== BACKPRESSURE CONCERN ADDRESSED ===

New concern: Fast batch depositor vs slow withdrawal processor.
  If a batch job fires 10,000 deposits without waiting for replies, and
  depositCh is unbounded, the channel queue grows to 10,000 entries,
  consuming memory and delaying withdrawal processing.

Policy chosen: Bounded buffer.
  depositCh = make(chan Request, 256)   // buffer 256 bursts

  Overflow behavior: sender blocks when buffer is full.
  This propagates backpressure to the batch job naturally —
  it cannot outrun the account owner.

  Observable: instrument len(depositCh) / cap(depositCh) as a gauge metric.
  Alert threshold: sustained > 80% full signals a throughput imbalance.

=== WHAT THIS ELIMINATES vs INTRODUCES ===

Eliminated:
  - Data race on balance (no shared reference exists)
  - Lock contention between deposit and withdraw paths
  - Risk of deadlock from lock ordering (no locks used)

Introduced:
  - Message-ordering race: concurrent deposit + withdraw arrive in
    non-deterministic order. Acceptable for this use case (bank ledger
    records all events; final balance is whatever the owner computed
    in arrival order).
  - Goroutine lifetime concern: the owner goroutine must be stopped.
    The `done` channel signals shutdown; callers must close it.
    (Full treatment: Rung 9.)
```

---

## Pitfalls

**Pitfall 1: "No shared memory means no races."**
The tell: a team adopts Go channels or Akka actors, removes all mutexes, then ships a bug where account balances are occasionally wrong after concurrent transfers.
Fix: distinguish *data races* (two threads touch shared memory simultaneously — architecturally eliminated) from *race conditions* (correctness depends on event ordering — still possible). Two concurrent "withdraw $500" messages may both arrive when the balance is $600; which one gets processed first determines whether the second one fails. That is a race condition. Design your protocol to handle it explicitly: the owner must enforce invariants, and callers must handle error responses gracefully.

**Pitfall 2: "Unbounded buffers are the simplest option."**
The tell: `make(chan Work)` gets bumped to `make(chan Work, 1_000_000)` to "stop the sender from blocking." The service runs fine in staging and dies in production after a traffic spike fills the queue and exhausts heap memory.
Fix: treat every channel buffer size as an explicit decision with documented reasoning. Default to bounded. Instrument queue depth. If senders blocking is a problem, fix the throughput imbalance rather than masking it with a larger buffer.

**Pitfall 3: "Actors can't deadlock."**
The tell: actor A sends a message to actor B and awaits a reply. Actor B, to compute its reply, sends a message to actor A and awaits a reply. Both are now blocked waiting for the other. The system hangs silently.
Fix: treat every request/reply interaction as a potential deadlock site. Avoid synchronous ask-and-wait in cycles. Prefer one-way messages where the original sender registers a callback or correlation ID rather than blocking. Apply a timeout to every blocking receive so that deadlocks manifest as timeouts rather than permanent hangs.

**Pitfall 4: "Channels are free."**
The tell: a tight inner loop spawns a new goroutine and a new channel per iteration to parallelize micro-tasks. The overhead of goroutine creation, channel allocation, and context switching dominates the useful work. Throughput is worse than the sequential version.
Fix: measure before optimizing for concurrency. Goroutines are cheap but not zero-cost. Channels involve synchronization and, if cross-thread, memory-barrier operations. For fine-grained work (sub-microsecond tasks), the overhead of the message-passing layer exceeds the cost of the work itself. Use a worker pool with pre-allocated channels rather than spawning per-item.

**Pitfall 5: "Fire a goroutine and forget it."**
The tell: `go processRequest(req)` scattered throughout a codebase. Under a traffic spike, 50,000 goroutines accumulate. The service's memory doubles. A goroutine blocked on a closed channel panics. Graceful shutdown takes thirty seconds as orphaned goroutines drain.
Fix: every goroutine must have an owner and a way to be stopped. Pass a `done` channel or a `context.Context` to every goroutine that may outlive its call site. Track goroutine counts with a `sync.WaitGroup` so shutdown can wait for all of them. This problem is large enough that Rung 9 is dedicated to it: structured concurrency exists precisely to enforce goroutine/task lifetimes via scope.

**Pitfall 6: "The channel is the lock — only one owner needed."**
The tell: a developer correctly gives ownership of state to one goroutine, but then passes a pointer to the owned struct out via a reply message "for efficiency." A receiver now holds a mutable reference to the owner's private state. The data race is back; the ownership model is a lie.
Fix: messages must be values, not shared references. If a reply contains data, it should be an immutable snapshot — a copy, a read-only interface, or an immutable value type. Never let a message carry a pointer to data that the owner will subsequently mutate. If you cannot afford the copy, reconsider the ownership model entirely: perhaps the receiver should become the new owner (ownership transfer semantics), at which point the original goroutine must never touch that memory again.

---

## Terms Used

**Message passing** — A concurrency model in which concurrent entities communicate exclusively by sending and receiving values rather than reading and writing shared memory. The sender does not know how or when the receiver will process the value; the channel or mailbox is the only coupling point.

**Actor** — The fundamental unit of computation in the actor model: a lightweight concurrent entity with private state, a mailbox, and a behavior. Actors can update state, send messages, and spawn child actors in response to a message. They process one message at a time and never expose their state directly.

**Mailbox** — The queue of pending messages for an actor, delivering them in FIFO order from each individual sender. The actor reads from its mailbox at its own pace. An unbounded mailbox can grow without limit; a bounded mailbox causes senders to block or receive an error when full.

**Supervision** — An actor model pattern in which a parent actor (supervisor) monitors child actors and applies a restart policy when a child crashes. Supervision trees are the actor model's answer to fault isolation and recovery, centralizing error handling at the topology level rather than inside individual message handlers.

**CSP (Communicating Sequential Processes)** — A formal model of concurrency in which independent sequential processes communicate by synchronizing on named channels. Processes have no shared state; all interaction is via send/receive on channels. Go's concurrency model is the most prominent practical embodiment.

**Channel** — In CSP-style systems, a typed conduit through which values are sent and received. A channel is a first-class value that can be passed around; it decouples sender from receiver identity. Channels may be unbuffered (rendezvous) or buffered.

**Goroutine** — Go's user-space concurrent task. Goroutines are multiplexed by the Go runtime onto OS threads, with starting costs measured in kilobytes of stack and microseconds. They are cheap enough to spawn per-request and per-connection.

**Rendezvous** — A synchronization point at which a sender and receiver must both be ready before a transfer occurs. An unbuffered channel forces rendezvous: the sender blocks until a receiver is waiting, and vice versa. Rendezvous provides maximum backpressure and simplest ordering reasoning.

**Select** — A Go language construct that waits on multiple channel operations simultaneously, proceeding with whichever is ready first. If multiple are ready simultaneously, one is chosen pseudorandomly. The `default` branch makes `select` non-blocking. Analogous to `poll`/`select` in OS I/O.

**Backpressure** — The mechanism by which a slow consumer signals a fast producer to slow down. In channel-based systems, a blocked send is backpressure. Proper backpressure prevents producers from overwhelming consumers and is the primary defense against unbounded queue growth.

**Bounded buffer** — A channel or mailbox with a fixed maximum capacity. When full, senders block (or receive an error), propagating backpressure upstream. Requires an explicit choice of capacity, which is a designdecision about acceptable burst depth and latency tolerance.

**Unbounded buffer** — A channel or mailbox with no capacity limit. Senders never block on a full queue. Hides backpressure; can lead to memory exhaustion under sustained load imbalance. Appropriate only when producer rate is provably bounded.

**Ownership** — The property that exactly one entity at a time is responsible for reading and writing a piece of mutable state. In message-passing systems, the owner is the actor or goroutine that holds the data in private. Transferring ownership means the previous owner irrevocably gives up its reference.

**Immutability** — The property of a value that cannot be changed after creation. Immutable values are safe to share across concurrent entities without synchronization because there is no mutation to race on. Messages in well-designed systems are immutable snapshots.

**Shared state** — Memory (or any resource) that two or more concurrent entities can read or write. In message-passing architectures, shared state is eliminated by concentrating mutation in a single owner.

**Mutable state** — State that can change over time. The source of all concurrency hazards involving memory. The actor/CSP approach confines mutation to a single owner rather than spreading it across threads.

**Race condition** — A situation in which program correctness depends on the timing or ordering of events. Data races (Rung 5) are one category; message-arrival-order races are another. Message passing eliminates data races but not race conditions in general.

**Data race** — The specific condition in which two concurrent threads access the same memory location with at least one write and no synchronization between them. Architecturally impossible in a pure message-passing system where no shared references exist.

**Non-determinism** — The property that a concurrent program may produce different results on different runs with the same inputs, due to variable scheduling, timing, or message arrival order. Message passing reduces non-determinism sources but does not eliminate them.

**Fire-and-forget** — Spawning a concurrent task without retaining a reference to it or a means of stopping it. Convenient but dangerous: the task has no structured lifetime and may leak indefinitely.

**User-space scheduling** — Scheduling of concurrent tasks (goroutines, actors, fibers) by the language runtime rather than the OS kernel. Enables very cheap task creation and context switching relative to kernel threads.

**Green thread** — A user-space thread managed by a runtime rather than the OS. Goroutines are a form of green thread. They have smaller stacks, faster creation, and cheaper context switches than OS threads.

**Deadlock** — A state in which two or more concurrent entities are each waiting for the other to proceed, resulting in permanent halting. Possible in message-passing systems via request/reply cycles.

---

## Going Deeper

**Read:**
- "Go Concurrency Patterns" — the original blog posts and talks from the Go team articulate the channel and select idioms concretely. Rob Pike's 2012 talk "Concurrency is not Parallelism" is a good complement.
- "Programming Erlang" by Joe Armstrong — the inventor of the model explaining supervision, let-it-crash, and the BEAM runtime in plain terms. Even if you never write Erlang, the mental model is valuable.
- Hoare's original 1978 CSP paper is dense but historically illuminating; a summary article will serve most practitioners.

**Practice:**
- Take any struct in a codebase you own that is currently protected by a `sync.Mutex` (or equivalent). Remove the mutex and redesign it as a goroutine owning private state and looping on `select` channels. Write out the full message protocol (Step 3) before writing any code.
- Deliberately induce a slow consumer: add a `time.Sleep` inside your owner loop and watch what happens to the channel buffer under load. Observe the difference between a bounded and an unbounded channel. Instrument `len(ch)` at intervals. This makes backpressure visceral rather than theoretical.
- Implement a small request/reply chain with three actors: Client → Account → Ledger. Have the Client send "transfer" requests. Identify every possible deadlock scenario. Add timeouts to every blocking receive. Observe how the failure mode changes from "hang forever" to "error returned to caller."

**Bridge to Rung 9 — Cancellation, Timeouts, and Structured Concurrency:**

Rung 8 answered the question of *how* concurrent entities communicate safely. Rung 9 answers a question Rung 8 deferred: *what happens when you need to stop?*

Notice that the artifact above includes a `done` channel — but it left the question of who closes it, when, and what happens to in-flight requests largely unaddressed. In real systems this is not a minor detail. A goroutine blocked on a channel with no one left to send to will hang forever. An actor waiting for a reply from a crashed peer will wait indefinitely if no timeout is set. A fan-out that spawns ten goroutines and then encounters an error needs to cancel the remaining nine.

Structured concurrency — the subject of Rung 9 — is the discipline of binding the lifetime of every concurrent task to a lexical scope, so that when the scope exits (normally or via error), all tasks it spawned are cancelled and waited for before proceeding. It is the answer to the fire-and-forget pitfall, and it is what turns message-passing systems from a collection of independently-running goroutines into a coherent, observable, controllable program. The `context.Context` type in Go and the nursery/task-scope pattern in other languages are the concrete mechanisms. Rung 9 covers all of this.

The key idea to carry into Rung 9: starting concurrent work is easy. The hard part — the part Rung 8 deliberately skipped — is ensuring that work stops correctly, that resources are released, that errors propagate to the right place, and that the program never enters a state where it is waiting for a task that has already been abandoned. That is structured concurrency.
