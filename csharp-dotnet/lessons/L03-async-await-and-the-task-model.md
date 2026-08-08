# Async/Await and the Task Model
> **Awaiting means yielding, not blocking**: `await` suspends the current method and gives the thread back to whoever needs it — it never just sits there waiting.

**Tier:** Novice  ·  **Lesson handle:** Convert a blocking I/O call chain to fully async with cancellation, then explain the deadlock `.Result` would have caused and why the async version avoids it.

---

## Intuition

Imagine a busy diner with one waiter. A customer orders a burger — the waiter walks to the kitchen window, drops the ticket, and then **stands there staring at the grill** until the burger is done. Nobody else gets served. The table in the corner that just needs a coffee refill waits three minutes for a cook they never needed.

That waiter is a thread doing blocking I/O.

Now imagine the waiter drops the ticket, pockets a claim check, and goes back to refill that coffee, take another order, drop another ticket. When the kitchen calls out "order up!", the waiter retrieves the claim check and carries the plate to the right table.

That claim check is a `Task`. The waiter going back to the floor is `await`. Nobody was blocked; the same waiter handled more customers in the same time.

This is the entire mental model. Async/await in C# is about **I/O concurrency, not parallelism**. You are not spinning up more threads to do work simultaneously. You are freeing the current thread to do other things while the I/O is in flight — a network call, a disk read, a database query — so that a web server handling hundreds of simultaneous requests does not need hundreds of threads sitting idle.

Threads are expensive. A thread stack occupies memory (typically around 1 MB). The OS has to context-switch between them. A server with 200 threads waiting on database calls is wasting resources it could spend doing CPU work. The same server with 200 async operations in flight might be running fine on a handful of threads.

The keyword pair `async`/`await` is the compiler's way of letting you *write* this non-blocking code in a style that looks synchronous — linear, readable, debuggable — while the compiler and runtime handle the machinery of suspending and resuming.

---

## What's Actually Happening

### Tasks vs Threads

A **`Thread`** is an OS-level construct. It has a stack, registers, and a scheduler slot. Creating one is not free.

A **`Task`** is a promise that some work will eventually complete. It does not own a thread. When you call an async I/O method like `HttpClient.GetAsync(...)`, the .NET runtime hands the request to the operating system's I/O completion port (on Windows) or its equivalent (epoll on Linux). The thread is released back to the thread pool. Later, when the OS signals that the response arrived, the runtime picks a thread-pool thread to continue running your code from where it left off.

Most of the time there is no "extra thread" running behind a `Task`. The async I/O just handed work to the OS and asked to be notified.

### The Async State Machine

When you write:

```csharp
public async Task<string> FetchPageAsync(string url)
{
    var response = await _httpClient.GetAsync(url);
    var content  = await response.Content.ReadAsStringAsync();
    return content;
}
```

The compiler does not keep this code as written. It **rewrites it into a state machine** — a class that tracks which "step" you are on and stores all the local variables that need to survive across an await point.

Roughly, after compilation the method becomes something like a `MoveNext()` method with a switch statement:

```
State 0: call GetAsync, save the awaiter, yield (return to caller)
State 1: (resumed after GetAsync completes) get response, call ReadAsStringAsync, save awaiter, yield
State 2: (resumed after ReadAsStringAsync completes) return content
```

Each time an `await`ed operation completes, the runtime schedules a call back into `MoveNext()` at the next state. The local variables (`response`, `content`) live in fields on the state machine object, not on the stack, which is why they survive across the suspension.

```mermaid
stateDiagram-v2
    [*] --> State0
    State0: State 0 - call GetAsync, save awaiter, yield
    State1: State 1 - resumed, call ReadAsStringAsync, save awaiter, yield
    State2: State 2 - resumed, return content
    State0 --> State1: GetAsync completes
    State1 --> State2: ReadAsStringAsync completes
    State2 --> [*]
```

*The state machine doesn't run top to bottom — it re-enters `MoveNext()` at a different state each time an awaited operation completes.*

You never write this state machine. The `async` keyword on the method signature is the signal to the compiler to generate it.

### Awaiting and Continuations

An **awaiter** is what you get when you call `.GetAwaiter()` on a `Task`. It implements `IsCompleted` and `OnCompleted`. When you `await` something:

1. The compiler checks `IsCompleted`. If the task is already done (common for cached results), execution continues synchronously — no suspension at all.
2. If it is not done, the compiler registers the rest of the method (`MoveNext()` from the next state) as an `OnCompleted` callback — the **continuation**.
3. The method returns an incomplete `Task` to its caller.
4. When the awaited operation finishes, the continuation fires.

```mermaid
flowchart TD
    A["await task"] --> B{"IsCompleted?"}
    B -->|"Yes"| C["Continue synchronously, no suspension"]
    B -->|"No"| D["Register rest of method as OnCompleted continuation"]
    D --> E["Return incomplete Task to caller"]
    E --> F["Awaited operation finishes later"]
    F --> G["Continuation fires"]
```

*Most of an `await`'s behavior hinges on one check: is the task already done, or does the method need to suspend and come back later?*

The continuation runs on a captured **synchronization context** (if one exists) or a thread-pool thread (if not).

### Synchronization Contexts and `ConfigureAwait`

A **synchronization context** (`SynchronizationContext`) is an abstraction over "how to get back to the right thread." ASP.NET Core deliberately does not have one — there is no "UI thread" in a web server. But older ASP.NET (pre-Core), WinForms, and WPF do. In those environments, continuations marshal back to a specific thread.

`ConfigureAwait(false)` tells the awaiter: "when resuming, don't try to marshal back to the original synchronization context; just use any thread-pool thread." In library code that does not need to touch UI elements, this is almost always the right call because it avoids unnecessary marshaling overhead and sidesteps a whole class of deadlocks (more on that below).

In ASP.NET Core application code, `ConfigureAwait(false)` is optional — there is no synchronization context to marshal back to — but using it in library code remains a good habit.

```csharp
// library code: don't capture the context
var data = await _httpClient.GetAsync(url).ConfigureAwait(false);
```

### Async All the Way Down

`await` can only appear inside an `async` method. An `async` method returns an incomplete `Task` to its caller. For that incomplete `Task` to actually complete, the caller must also `await` it. This creates a rule of thumb: **async should propagate all the way up the call stack**, from the lowest I/O call to the outermost entry point.

If you stop the chain in the middle by calling `.Result` or `.Wait()`, you block a thread. In the wrong context, that causes a deadlock.

### Cancellation Tokens

Most async APIs accept a `CancellationToken` — a lightweight signal that a caller wants to abandon the operation. Tokens flow in via parameters and are **passed through** at every async call in the chain.

```csharp
public async Task<string> FetchPageAsync(string url, CancellationToken ct)
{
    var response = await _httpClient.GetAsync(url, ct);
    var content  = await response.Content.ReadAsStringAsync(ct);
    return content;
}
```

Callers create a `CancellationTokenSource`, optionally with a timeout, and hand its `.Token` down:

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(10));
var result = await FetchPageAsync("https://example.com", cts.Token);
```

If the token is cancelled — by timeout, by the caller calling `cts.Cancel()`, or in ASP.NET Core by the framework when the HTTP request aborts — any downstream `await` that respects the token will throw `OperationCanceledException`. Your code does not need to poll; the plumbing handles it.

---

## The Classic Deadlock

This is one of the most important things to understand in all of .NET async programming.

Consider this scenario: you are in an environment that *has* a synchronization context (classic ASP.NET, WinForms, WPF, or a unit test framework that captures it).

```csharp
// DON'T DO THIS
public string GetDataBad()
{
    // .Result blocks the current thread and waits for the Task to finish
    return FetchPageAsync("https://example.com", CancellationToken.None).Result;
}
```

Here is exactly what happens:

1. `GetDataBad` calls `FetchPageAsync` and gets back an incomplete `Task`.
2. `.Result` **blocks the calling thread** — it sits there doing nothing, waiting.
3. Inside `FetchPageAsync`, the HTTP call completes. The continuation is now ready to run.
4. The continuation needs to marshal back to the **synchronization context** (the thread that is currently blocked).
5. That thread is blocked waiting for the continuation.
6. **Deadlock.** Neither side can proceed.

```mermaid
sequenceDiagram
    participant T1 as Calling Thread (T1)
    participant FPA as FetchPageAsync
    participant HTTP as HTTP call

    T1->>FPA: call FetchPageAsync(...).Result
    FPA->>HTTP: await GetAsync(...)
    T1->>T1: .Result blocks, waiting for the Task
    HTTP-->>FPA: response arrives, continuation ready to run
    FPA->>T1: continuation needs to marshal back to T1
    Note over T1,FPA: T1 is blocked waiting for .Result, continuation can never run, deadlock
```

*T1 is both the thread the continuation needs and the thread stuck blocking on `.Result` — neither can move.*

The async version avoids this entirely because `await` does not block the calling thread. It registers a continuation and returns. The calling thread is free. When the HTTP call completes, the continuation runs. No thread is holding a lock on the synchronization context.

ASP.NET Core avoids this class of deadlock by not installing a synchronization context at all. But if you ever work in a framework that does, or you write library code that might run in one, `.Result` and `.Wait()` are landmines.

The fix is always the same: **`await` instead of `.Result`**.

```csharp
// DO THIS
public async Task<string> GetDataGoodAsync()
{
    return await FetchPageAsync("https://example.com", CancellationToken.None);
}
```

---

## The Workflow (Copy This)

Follow these steps each time you convert a synchronous I/O call chain to async.

**1. Identify every blocking I/O call in the chain.**

Look for: `File.ReadAllText`, `WebClient.DownloadString`, `HttpClient.GetAsync(...).Result`, any `.Wait()` or `.Result`, `Thread.Sleep`.

**2. Replace each one with its async counterpart.**

| Blocking | Async |
|---|---|
| `File.ReadAllText(path)` | `await File.ReadAllTextAsync(path, ct)` |
| `File.WriteAllText(path, text)` | `await File.WriteAllTextAsync(path, text, ct)` |
| `httpClient.GetAsync(url).Result` | `await httpClient.GetAsync(url, ct)` |
| `Thread.Sleep(ms)` | `await Task.Delay(ms, ct)` |
| `stream.Read(buf, 0, len)` | `await stream.ReadAsync(buf, 0, len, ct)` |

**3. Mark each method containing an `await` with the `async` keyword.**

The method's return type changes:
- `void` → `async Task` (only for top-level event handlers; avoid async void elsewhere)
- `T` → `async Task<T>`
- `Task<T>` → `async Task<T>` (already a Task, just add `async`)

**4. Thread `CancellationToken ct` through every method signature.**

Pass it to every awaited call that accepts one. Do not create new `CancellationTokenSource` objects in the middle of the chain — pass the original token down.

**5. Let the async propagate all the way up.**

If a method now returns `Task<T>`, its callers must `await` it, which means they become `async`, which means their callers must `await` them, and so on. Do not stop the chain with `.Result`.

**6. Add `ConfigureAwait(false)` on awaits in library/infrastructure code.**

Application code in ASP.NET Core can omit this since there is no sync context. Library code should include it.

**7. Verify the full call stack compiles with no sync-over-async calls remaining.**

Search for `.Result`, `.Wait()`, and `GetAwaiter().GetResult()` — each is a potential deadlock or thread starvation site.

---

## Produce the Artifact

Start with a project from rung 1 or create a new console app:

```bash
dotnet new console -n AsyncDemo
cd AsyncDemo
```

Add `HttpClient` support (it is in-box; no package needed for basic usage).

### Step 1: The blocking version (the "before")

Create `FileProcessor.cs`:

```csharp
using System.Net.Http;

namespace AsyncDemo;

// BEFORE: blocking I/O — every call holds a thread while waiting
public class FileProcessorBlocking
{
    private readonly HttpClient _http;

    public FileProcessorBlocking(HttpClient http)
    {
        _http = http;
    }

    // Reads a list of URLs from a file, fetches each one, writes word counts to an output file
    public void ProcessUrls(string inputPath, string outputPath)
    {
        // Blocks a thread reading from disk
        var lines = File.ReadAllLines(inputPath);

        var results = new List<string>();

        foreach (var url in lines)
        {
            if (string.IsNullOrWhiteSpace(url)) continue;

            // Blocks a thread waiting for an HTTP response
            var response = _http.GetAsync(url).Result;          // .Result = sync-over-async
            var body     = response.Content.ReadAsStringAsync()
                                   .Result;                      // .Result again

            var wordCount = body.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length;
            results.Add($"{url}: {wordCount} words");
        }

        // Blocks a thread writing to disk
        File.WriteAllText(outputPath, string.Join(Environment.NewLine, results));

        Console.WriteLine($"Done. Results written to {outputPath}");
    }
}
```

### Step 2: The async version (the "after")

Create `FileProcessorAsync.cs`:

```csharp
using System.Net.Http;

namespace AsyncDemo;

// AFTER: fully async — threads are free during every I/O operation
public class FileProcessorAsync
{
    private readonly HttpClient _http;

    public FileProcessorAsync(HttpClient http)
    {
        _http = http;
    }

    public async Task ProcessUrlsAsync(
        string inputPath,
        string outputPath,
        CancellationToken ct = default)
    {
        // Free the thread while disk I/O completes
        var lines = await File.ReadAllLinesAsync(inputPath, ct)
                              .ConfigureAwait(false);

        var results = new List<string>();

        foreach (var url in lines)
        {
            if (string.IsNullOrWhiteSpace(url)) continue;

            // Cancellation is checked at every await point; if ct is cancelled,
            // an OperationCanceledException propagates up immediately
            ct.ThrowIfCancellationRequested();

            // Free the thread while the HTTP round-trip is in flight
            var response = await _http.GetAsync(url, ct)
                                      .ConfigureAwait(false);

            var body = await response.Content
                                     .ReadAsStringAsync(ct)
                                     .ConfigureAwait(false);

            var wordCount = body.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length;
            results.Add($"{url}: {wordCount} words");
        }

        // Free the thread while disk I/O completes
        await File.WriteAllTextAsync(
            outputPath,
            string.Join(Environment.NewLine, results),
            ct).ConfigureAwait(false);

        Console.WriteLine($"Done. Results written to {outputPath}");
    }
}
```

### Step 3: Wire it up in `Program.cs`

```csharp
using AsyncDemo;

// Create a sample input file
var inputPath  = "urls.txt";
var outputPath = "results.txt";

await File.WriteAllTextAsync(inputPath, """
    https://example.com
    https://httpbin.org/get
    """);

var http = new HttpClient();
var processor = new FileProcessorAsync(http);

// CancellationTokenSource with a 30-second timeout across the whole operation
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));

try
{
    await processor.ProcessUrlsAsync(inputPath, outputPath, cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("Operation was cancelled or timed out.");
}
catch (HttpRequestException ex)
{
    Console.WriteLine($"HTTP error: {ex.Message}");
}

Console.WriteLine("Program complete.");
```

Run it:

```bash
dotnet run
```

### Step 4: Demonstrate the deadlock (read-only — don't ship this)

Add this to understand the deadlock, but **do not call it in production**:

```csharp
// DEADLOCK DEMONSTRATION — for understanding only
// Only safe to run in ASP.NET Core (no sync context) or a plain console app.
// Would deadlock in classic ASP.NET, WPF, or WinForms.
public static class DeadlockDemo
{
    private static readonly HttpClient _http = new();

    // This simulates what .Result does: blocks the current thread
    public static string SyncOverAsync_WouldDeadlockInSyncContext()
    {
        // In an environment with a synchronization context:
        // 1. This call starts FetchAsync and blocks the current thread with .Result
        // 2. FetchAsync internally does: var resp = await _http.GetAsync(url)
        // 3. When GetAsync completes, the continuation tries to marshal back
        //    to the captured synchronization context
        // 4. That context's thread is blocked here, waiting for .Result
        // 5. Deadlock: the continuation can never run; .Result can never return
        return FetchAsync("https://example.com").Result; // <-- the problem
    }

    private static async Task<string> FetchAsync(string url)
    {
        // Note: no ConfigureAwait(false) here — so the continuation WILL try
        // to come back to the captured sync context
        var resp = await _http.GetAsync(url);
        return await resp.Content.ReadAsStringAsync();
    }

    // The fix: await all the way up
    public static async Task<string> AsyncAllTheWayAsync()
    {
        return await FetchAsync("https://example.com");
        // Now the thread is not blocked; the continuation can run freely
    }
}
```

Write in a comment block or in your notes:

> `.Result` on line X blocks thread T1. The HTTP response arrives and the runtime needs T1 (the sync context thread) to run the continuation. T1 is busy waiting for `.Result`. The continuation cannot run, so `.Result` never returns. Deadlock.
>
> `await` on line X suspends the method and returns an incomplete `Task` to the caller, freeing T1. When the HTTP response arrives, a thread-pool thread picks up the continuation and runs it. No thread was ever blocked.

### Step 5: The written explanation (your artifact)

In your project folder, create `NOTES.md` with the following filled in from your own understanding:

```markdown
## Deadlock explanation

When I call `.Result` on a Task in a context that has a SynchronizationContext:

1. [describe what happens to the thread]
2. [describe what the continuation needs]
3. [describe why those two things conflict]

## Why async avoids it

1. [describe what await does to the calling thread]
2. [describe where the continuation runs]
3. [describe why there is no conflict]

## Cancellation

The CancellationToken flows through the chain because:
- [your answer]

If I forget to pass ct to one of the awaited calls:
- [what happens — does it still cancel? does it cancel immediately or eventually?]
```

---

## Pitfalls

### 1. `async void` methods

**The mistake:** marking a method `async void` so it can be used as an event handler or "fire and forget."

```csharp
// BAD: exceptions from async void are unobserved and crash the process
private async void Button_Click(object sender, EventArgs e)
{
    await DoWorkAsync();
}
```

The only legitimate use of `async void` is event handlers that the framework requires to return `void`. Even then, wrap the body in try/catch.

**The fix:** prefer `async Task` and `await` from the caller. For true fire-and-forget that you want to detach, use `Task.Run` deliberately with logging, not `async void` silently.

### 2. `.Result` and `.Wait()` (sync-over-async)

**The mistake:** blocking a thread to get a value out of a `Task`:

```csharp
var data = SomeAsyncMethod().Result;
```

**The fix:** `await` all the way up. If you are at the very top of a call chain (a console app's `Main`, a test method), use `async Task Main(string[] args)` or the test framework's async test method support.

### 3. Forgetting to pass the cancellation token

**The mistake:**

```csharp
public async Task DoWorkAsync(CancellationToken ct)
{
    var data = await File.ReadAllTextAsync("input.txt"); // ct not passed!
    await _http.GetAsync("https://example.com");         // ct not passed!
}
```

The token is never observed. Even if the caller cancels, nothing happens until the next line that does check the token (or until the operation finishes naturally).

**The fix:** pass `ct` to every async call that accepts it. Treat it like a required parameter even when it is marked `default`.

### 4. Calling `ConfigureAwait(false)` inconsistently in library code

**The mistake:** putting `ConfigureAwait(false)` on the first `await` in a method but not on later ones:

```csharp
var a = await GetAAsync().ConfigureAwait(false);
var b = await GetBAsync(); // forgot — may re-capture sync context
```

**The fix:** every `await` in a library method gets `ConfigureAwait(false)`. Every one.

### 5. Creating tasks with `Task.Run` for I/O work

**The mistake:**

```csharp
// Offloads I/O to a thread-pool thread — wastes the thread
var data = await Task.Run(() => File.ReadAllText("input.txt"));
```

`Task.Run` is for CPU-bound work you want to push off the calling thread. For I/O work, the async API (`File.ReadAllTextAsync`) does not spin up a thread at all. Using `Task.Run` for I/O buys you nothing and costs a thread.

**The fix:** use the native async I/O API. Reserve `Task.Run` for computation (image processing, parsing, sorting large datasets).

### 6. Awaiting in a tight loop without cancellation checks

**The mistake:**

```csharp
foreach (var url in tenThousandUrls)
{
    var result = await _http.GetAsync(url, ct);
    // ... process result ...
}
```

If `ct` is cancelled between two iterations, the cancellation will not be observed until the next `GetAsync` call, which may or may not notice quickly.

**The fix:** add `ct.ThrowIfCancellationRequested()` at the top of the loop body for tight loops where latency of cancellation matters.

### 7. Ignoring the returned Task from an async method

**The mistake:**

```csharp
// The Task is not awaited; exceptions are silently lost
_ = processor.ProcessUrlsAsync(path, output);
Console.WriteLine("Done!"); // runs immediately, before processing finishes
```

**The fix:** always `await` the returned `Task` unless you have a deliberate reason to detach (logging, fallback, structured concurrency). If you do detach, observe exceptions explicitly with `.ContinueWith(t => Log(t.Exception), TaskContinuationOptions.OnlyOnFaulted)`.

---

## Terms Used

**`Task`**
A .NET type representing an asynchronous operation that will eventually produce a result (or complete without one). It is not a thread; it is a promise.

**`Task<T>`**
A `Task` that will eventually produce a value of type `T` when it completes.

**`async`**
A modifier on a method that tells the compiler to rewrite it as a state machine. Required to use `await` inside the method.

**`await`**
An operator that suspends the current async method until the awaited `Task` completes, then resumes execution at the next statement. Does not block the calling thread.

**State machine**
The class the C# compiler generates from an `async` method. It implements `IAsyncStateMachine` and contains a `MoveNext()` method with a switch over the current state. Local variables are stored as fields so they survive suspension.

**Continuation**
The code that runs after an `await`ed operation completes. Registered as a callback on the awaiter when the operation is not yet done.

**`CancellationToken`**
A struct passed through async call chains to signal that a caller wants to abort the operation. Observed by async APIs; throws `OperationCanceledException` when cancelled.

**`CancellationTokenSource`**
The object that owns a `CancellationToken`. Calling `.Cancel()` or setting a timeout signals all tokens derived from it.

**`SynchronizationContext`**
An abstraction over "which thread (or context) continuations should return to." UI frameworks install one; ASP.NET Core does not.

**`ConfigureAwait(false)`**
Tells the awaiter not to capture the current synchronization context. Continuations will run on any available thread-pool thread. Preferred in library code.

**Sync-over-async**
The anti-pattern of blocking a thread on an async operation using `.Result`, `.Wait()`, or `GetAwaiter().GetResult()`. Can deadlock in environments with a synchronization context and causes thread starvation in any environment.

**Deadlock (async-specific)**
A situation where a blocked thread holds the synchronization context a continuation needs, and the continuation cannot run until the thread is free, but the thread is waiting for the continuation. Neither side can proceed.

**Thread pool**
A managed collection of reusable threads. Async I/O operations post their completions back to the thread pool when done, avoiding the need to dedicate a thread to each outstanding I/O.

**`async void`**
An async method returning void instead of Task. Exceptions from it are not observable by callers and crash the process if unhandled. Legitimate only for framework event handlers.

**`Task.Run`**
Schedules a delegate to run on the thread pool. Used for CPU-bound work; not appropriate for I/O work that has a native async API.

**`OperationCanceledException`**
The exception thrown when an async operation is cancelled via a `CancellationToken`. Should be caught separately from general exceptions to handle cancellation cleanly.

---

## Going Deeper

**Understand the state machine in detail.** SharpLab (sharplab.io) can show you the compiler-generated code for any async method. Paste `FileProcessorAsync.ProcessUrlsAsync` and read the generated class to see exactly what the compiler built. This demystifies `async`/`await` permanently.

**Study `ValueTask<T>`.** For hot paths where the result is often available synchronously (caches, pooled resources), `Task<T>` allocates a heap object on every call. `ValueTask<T>` is a struct that avoids the allocation in the synchronous-completion case. L08 (EF Core query performance) will encounter this in high-throughput read paths.

**Learn `IAsyncEnumerable<T>`.** Streaming async sequences — where you process items as they arrive rather than buffering all of them — use `await foreach` and `IAsyncEnumerable<T>`. This is the async equivalent of `IEnumerable<T>` and will make sense once you finish rung 4 on LINQ and deferred execution.

**Read the MSDN guidance on `ConfigureAwait`.** Stephen Toub's "ConfigureAwait FAQ" is the canonical reference. It explains every edge case of synchronization context capture and when `false` is and isn't appropriate.

**Bridge to rung 4 (LINQ and Deferred Execution).** The next lesson introduces `IEnumerable<T>` lazy pipelines — the same "define the operation now, execute it later" model that async captures. Understanding how deferred execution works in LINQ is the conceptual key that makes EF Core's `IQueryable<T>` make sense: EF builds a query description lazily and translates it to SQL only when you actually iterate — a pattern that runs directly parallel to how the async state machine suspends and resumes.
