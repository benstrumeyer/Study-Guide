# L02 — Reading the Evidence the System Already Gives You

> **The system has already filed its report**: before you touch a single line of code, read what it handed you — stack trace, error type, log output, exit code — and you will know where to look.

**Tier:** Beginner  ·  **Lesson handle:** An annotated real stack trace marking your-code vs. framework frames, where the error surfaced vs. where the cause likely lives, the error family, and the one print statement you would add and exactly what it confirms.

---

## Intuition

Imagine a car crash. By the time the police arrive, the scene is already full of evidence: skid marks on the pavement, the position of each car, where the glass landed, which airbags deployed. A detective who walks up to that scene and immediately starts hypothesizing that maybe the steering column failed, or maybe the driver had a medical episode, without first crouching down to read the skid marks, is doing it backwards. The skid marks tell you how fast the car was moving and where it started to brake. The glass pattern tells you which car hit which. The airbag tells you the force vector. None of that required touching anything. All of it was recorded at the moment of impact.

A stack trace is the same thing. At the exact instant your program crashed, the runtime took a photograph: every function that was in the middle of executing, in the order they called each other, annotated with file names and line numbers. It wrote this photograph to your terminal and stopped. Most beginners glance at the top line, go "I don't understand this," and start adding print statements or changing code. That is exactly like the detective arriving at the crash scene, glancing at the skid marks for half a second, and then driving to the nearest garage to ask if any cars came in recently.

The lesson of this rung is a single discipline: stop before you do anything, and read the whole report. Read it as data, not as a wall of red text to be feared. Every part of that report — the exception type, the message, the frame list, the log lines above it, the exit code the process returned — was emitted for a reason. When you learn to read it fluently, you will often know what the bug is and roughly where it lives before you have changed a single character of source code.

There is a spectrum of investigative cost, and reading existing output sits at the cheapest end. Adding a targeted print statement costs a little more. Opening a full debugger (covered at Rung 5) costs more still. You almost always start at the cheap end and only escalate when you have exhausted the cheaper evidence. Most beginner bugs are fully diagnosable from the free evidence alone. You just have to read it.

---

## What's Actually Happening

### What a stack trace is

When a program runs, every function call adds a frame to the call stack. A frame holds the function's local variables, the line of code currently executing inside that function, and a return address so execution knows where to go when the function finishes. The call stack is the live record of "who called whom, and we haven't returned yet."

When the runtime raises an unhandled exception — a crash — it freezes that stack and serializes it into human-readable text. This is the stack trace. The result is a list of frames, newest at the top and oldest at the bottom. "Newest" means most recently called; "oldest" means the entry point of the program, often main, or whatever bootstrapping function started the whole chain.

Here is a simplified Python-style stack trace to read against:

```
Traceback (most recent call last):
  File "app.py", line 42, in handle_request
    result = process_user(user_id)
  File "users.py", line 17, in process_user
    return build_profile(user_id)
  File "profiles.py", line 88, in build_profile
    name = user["name"]
KeyError: 'name'
```

Read it from the bottom up. The bottom frame is the outermost caller — handle_request in app.py at line 42. That function called process_user (users.py, line 17). That function called build_profile (profiles.py, line 88). At line 88 of profiles.py, the crash happened: a KeyError because the dictionary being indexed did not have a key called 'name'.

The top frame is where execution was standing at the moment the exception was raised. The bottom frame (or the first one that belongs to your code if the entry point is a framework) is the outermost point in the call chain.

### Your code versus framework frames

Most modern programs don't run in a vacuum. They run inside a web framework, a test runner, an ORM, a task queue. The stack trace will include frames from that infrastructure. You did not write those frames, and the bug almost certainly does not live there. Learning to visually distinguish "your code" frames from "library" frames is one of the most valuable pattern-recognition habits you can build.

In Python, library frames typically come from site-packages paths. In JavaScript/Node, they come from node_modules. In Java, they come from packages that are not yours. In Go, they often come from the standard library or imported module paths.

When you read a trace, scan down the list until you find the first frame that lives in a file you own. That is your highest-priority frame. It is the topmost point in the call chain where you had control. Start your analysis there.

Some traces also have a "caused by" or "inner exception" block — a second trace attached below the first. This is critical and frequently ignored. The outer exception is often a generic wrapper (something like RuntimeError: failed to handle request). The inner exception, the one that triggered the outer one, is where the actual diagnostic information lives. Always read to the end of the trace. Never stop after the first exception block.

```javascript
try {
  await db.query(sql);
} catch (dbErr) {
  throw new Error("failed to load user profile", { cause: dbErr });
}
// Later, unhandled:
// Error: failed to load user profile
//     at loadProfile (profile.js:12)
// Caused by: ConnectionRefusedError: connect ECONNREFUSED 127.0.0.1:5432
```

*The outer error names where the code gave up; `err.cause` (or a "caused by" block) usually names why.*

### The key insight: surfaced-here is not caused-here

This is the conceptual shift that separates beginners from people who can actually debug.

Line 88 of profiles.py — the line flagged by the error — is where the crash became visible to the runtime. It is where the code tried to do something with a value that turned out to be wrong. But the value did not become wrong at line 88. It became wrong somewhere earlier in the chain. Something upstream failed to put 'name' into the dictionary, or put it under a different key, or returned a different object altogether. Line 88 is the crime scene. The crime was committed somewhere else.

Every exception type tells you a story about this distinction:

- A null-dereference or AttributeError or TypeError: "I tried to use a value here, but the value was not what I expected." The bug is wherever that value was produced or set.
- An IndexError or ArrayIndexOutOfBoundsException: "I tried to access an index that doesn't exist in this collection." The bug might be here (wrong index calculation) or earlier (the collection was built with fewer elements than expected, or the index was stored and became stale).
- A KeyError: "I assumed this key exists in this dictionary, but it doesn't." The bug is wherever the dictionary was populated, or wherever the assumption about its structure originated.
- An UnhandledPromiseRejection (JavaScript): "An async operation failed and nothing caught it." The actual error is usually in the inner cause.
- A PermissionError or FileNotFoundError: "The filesystem operation failed." This is often not a code bug at all — it is a deployment or environment issue.

Learning to classify the exception family immediately tells you what kind of upstream cause to go looking for. This is differential diagnosis: you are not reading the error to know what happened (the trace already told you), you are reading it to know what class of thing to look for next.

### Exception type and message as structured data

Treat the exception type as a category. Treat the message as a clue within that category. Together they are structured data, even when they look like prose.

Consider: `TypeError: Cannot read properties of undefined (reading 'map')`. Type: TypeError. Message structure: "you tried to read a property called 'map' off something that was undefined." You immediately know: somewhere above this line, something that was supposed to be an array came back as undefined. Probable causes: an async operation that hasn't resolved yet; a fetch that returned null on failure; an API response with a different shape than expected; an object property that was misspelled elsewhere.

Compare that to a beginner's interpretation of the same error: "something is wrong with .map." No. Nothing is wrong with .map. .map works fine. The thing .map was called on was undefined, and that's someone else's fault, somewhere upstream.

This reframe — reading the error type as telling you the category of the upstream defect, not as condemning the line where the crash happened — is the mental model that makes stack traces useful.

### Other free evidence: logs, console output, exit codes

The stack trace is not the only pre-existing evidence. Before the crash, your program was almost certainly generating other output. Logs that ran in the minutes or seconds before the crash often tell you exactly what state the system was in when things went wrong. Look for:

- Warnings emitted before the exception. Many libraries emit a warning before a failure. "Deprecated: this method will be removed" often precedes a crash when that removal happens. "Connection pool exhausted" often precedes a timeout.
- The last successful log line before the crash. If the last thing logged was "starting to process user 4821" and then the crash happened in the user-processing code, you have a strong lead about which data triggered the failure.
- Repeated error patterns. If the same error appears five times in rapid succession, that is different from an error that appears once in an otherwise clean log.

Exit codes are a simpler signal than logs, but they matter in scripting and CI. A process that exits with code 0 succeeded. Any non-zero exit code means failure. The specific number often has meaning: by convention, code 1 is a general error, code 2 often means misuse of a command, code 127 means the command was not found, code 130 means terminated by Ctrl-C (SIGINT), and code 137 means killed by the OS (often because it ran out of memory). Seeing exit code 137 in a CI failure immediately tells you to look at memory usage rather than at your application logic.

Read logs before doing anything else. They are the cheapest evidence after the stack trace itself, and they are already there.

### The deliberate print statement

Sometimes — not always, but sometimes — the free evidence tells you roughly what went wrong and roughly where, but not precisely which value was wrong. A single, targeted print statement placed to answer one specific question is a legitimate and powerful tool.

The key discipline is: deliberate, not scattered.

A scattered print strategy looks like this: you add print statements on line 10, line 25, line 30, line 45, line 60, and then run the program. The output is a wall of values with no clear structure. You stare at it trying to figure out which one is wrong. You add more print statements. The noise compounds.

A deliberate print strategy looks like this: you have read the stack trace and classified the error. You know what value was wrong at line 88. You form a specific question: "What was in the user dictionary when build_profile received it?" You add one print statement right before line 88 that prints the full dictionary. You run the program. The output answers exactly that one question. If the dictionary is missing 'name', you now know: build_profile received bad data. Your investigation moves one layer upstream. You move the print statement to the call site of build_profile and ask: "What did process_user return?" You keep moving upstream, one question at a time, until you find the point where the bad value was introduced.

One print statement, one question. Answer the question. Remove the print statement when you are done. This discipline keeps your investigation moving in a straight line instead of accumulating noise.

The print statement belongs at the cheap end of the investigative spectrum — cheaper than a full debugger, but more expensive than reading existing output. Reach for it when the existing output is not specific enough, and reach for the debugger (Rung 5) when you need to inspect state interactively across many runs, or when the call chain is complex enough that moving a print statement repeatedly becomes tedious.

### Reading order summary

When you encounter an error, this is the order in which you extract evidence:

1. Read the full exception type and message — what family, what the message says specifically
2. Read the full stack trace from bottom to top — find your topmost frame, distinguish your code from library code
3. Check for inner/caused-by exceptions — often the real story is there
4. Scroll up in the terminal to see log output before the crash — last successful operations, warnings
5. Note the exit code if the program was invoked from a shell or CI
6. If and only if the above is not specific enough, add one deliberate print statement targeting one specific value

Do all of this before changing any code.

---

## The Workflow (copy this)

Use this sequence every time you encounter an error you don't immediately understand.

**Step 1: Read the full error output without interrupting yourself.**
Scroll to see the whole thing. Do not stop at the first unfamiliar word. Read the exception type, read the message, read all the frames, check if there is a "caused by" or inner exception at the bottom.

**Step 2: Identify the exception family.**
Ask: is this a null/undefined access? A type mismatch? An index out of range? A key not found? A permission/IO failure? An unhandled promise rejection? The family tells you what category of upstream defect to look for.

**Step 3: Locate your topmost frame.**
Scan the frame list for the first file path that belongs to code you wrote. That is your entry point into the investigation.

**Step 4: Distinguish surfaced-here from caused-here.**
Ask: what value was wrong at that line? Where was that value set or produced? The crash location is downstream of the defect.

**Step 5: Check the log output above the crash.**
Look for warnings, for the last successful operation, for repeated error patterns. Note anything that describes the state of the system in the moments before the crash.

**Step 6: Note the exit code if relevant.**
If the program was invoked as a subprocess or in CI, the exit code may narrow the cause category.

**Step 7: Form one specific question about one specific value.**
If the above steps leave you uncertain about a specific value, write down the exact question: "What is the value of X at the point where Y calls Z?"

**Step 8: Place one deliberate print statement to answer that question.**
Run the program. Read the output. Answer the question. Update your mental model of where the defect lives.

**Step 9: Remove the print statement.**
Once you have the answer, remove it. Do not accumulate dead instrumentation.

**Step 10: Move upstream and repeat from Step 7 if needed.**
If the value was bad but you do not yet know why, move one frame upstream and ask the next question.

---

## Produce the Artifact

Your handle for this lesson is an annotated stack trace. Take any real error your program has produced (or use the template below), and annotate it with the four markers listed. If you do not have a real error available, use the template as-is and fill in the annotations.

```
# ANNOTATED STACK TRACE — Lesson L02 artifact

## Raw trace

Traceback (most recent call last):
  File "framework/server.py", line 201, in _dispatch       ← [A] FRAMEWORK FRAME
    response = handler(request)
  File "framework/middleware.py", line 88, in __call__     ← [A] FRAMEWORK FRAME
    return self.next(request)
  File "app/routes.py", line 34, in get_user_profile       ← [B] MY CODE — entry point
    profile = ProfileService.get(request.user_id)
  File "app/services/profile.py", line 67, in get          ← [B] MY CODE
    return build_response(db_record)
  File "app/services/profile.py", line 112, in build_response  ← [C] SURFACED HERE
    name = record["display_name"]
KeyError: 'display_name'                                   ← [D] ERROR FAMILY


## Annotations

[A] FRAMEWORK FRAMES
    Files: framework/server.py, framework/middleware.py
    These are library code. The bug almost certainly does not live here.
    The framework is doing its job — routing a request to our handler.

[B] MY CODE — TOPMOST FRAME = app/routes.py line 34
    This is the first file I own. My investigation starts here.
    Call chain I control: routes.py → profile.py (get) → profile.py (build_response)

[C] WHERE THE ERROR SURFACED: app/services/profile.py, line 112
    The code tried to read key 'display_name' from a dict and it wasn't there.
    This is NOT necessarily where the bug is. The dict was passed in from upstream.

[D] ERROR FAMILY: KeyError (key not found in dictionary)
    Upstream cause to look for: wherever `db_record` was built/fetched/mapped.
    The key 'display_name' is either absent from the DB row, or the field has a
    different name in this environment (e.g., 'name' vs 'display_name'), or the
    fetch returned an empty/fallback dict that lacks this field entirely.

## Where the bug likely lives (not line 112)
    Most probable cause: the database query in profile.py `get()` or its caller
    returned a record that uses a different key name, or returned a None/empty
    object on a not-found case that wasn't handled before build_response was called.
    Next question: "What is the value of `db_record` when it arrives at build_response?"

## One print statement I would add
    Location: app/services/profile.py, line 111 (one line before the crash)
    Content:  print("DEBUG db_record keys:", list(record.keys()))
    What it confirms: whether the key is absent entirely, or just named differently,
    which tells me whether to look at the DB schema mapping or at the not-found guard.
    Remove after: yes, once I have the answer.
```

Fill this template in with a real stack trace from your own project. If the trace is from JavaScript, the frame format will be different (function names and file paths listed differently), but the four annotations apply identically: mark library frames, mark your topmost frame, mark the surfaced line, name the error family, and write the one print statement you would add.

---

## Pitfalls

**Pitfall 1: Reading only the top line.**
The tell: you see `KeyError: 'display_name'` and immediately search for 'display_name' in your codebase, without reading what called the crashing function or what called that. You end up in the right file but at completely the wrong layer, changing defensive code around the crash site when the actual defect is two frames upstream.
Fix: always read the full trace from bottom to top before doing anything. The top line is the symptom. The frame list is the map.

**Pitfall 2: Assuming the surfaced line is the bug.**
The tell: you open the file at the line number the error reports and start editing it — adding a guard, changing the logic — without asking why the value was wrong in the first place. You paper over the symptom and the underlying defect reappears in a slightly different form later.
Fix: before touching any code, ask "what value was wrong here, and where was it set?" Treat the crash line as a signpost pointing upstream, not as the location of the problem.

**Pitfall 3: Ignoring "caused by" / inner exceptions.**
The tell: the trace is long, you read the first exception block, it says something generic like `RuntimeError: request failed`, and you go looking for what could cause a generic request failure. Meanwhile the inner exception three lines below says `ConnectionRefusedError: [Errno 111] Connection refused` — which immediately tells you the database or downstream service is unreachable.
Fix: always read to the end of the trace. Inner exceptions, "caused by" blocks, and chained exceptions carry the most specific diagnostic information in the whole output.

**Pitfall 4: Scattering print statements without forming a question first.**
The tell: you add five print statements across three files, run the program, get a wall of output, and feel more confused than before. You add more. The noise grows. You lose track of which prints correspond to which run.
Fix: before adding any print statement, write down in a comment or on paper the specific question you are trying to answer. Add exactly one print statement. Run. Read. Answer the question. Remove the print. Only then, if needed, add the next one.

**Pitfall 5: Not clearing logs between runs.**
The tell: you are reading what you think is the latest error output, but it is actually from three runs ago. You spend time investigating a path that your most recent code change already fixed, or you see a pattern in the logs that belongs to a previous failure mode.
Fix: before each debugging run, either clear the log file, scroll to the very bottom of terminal output so you know exactly where the new run starts, or add a clear visual marker (a timestamp, a run-counter line) so you can unambiguously identify which output belongs to which invocation.

**Pitfall 6: Treating error messages as opaque noise.**
The tell: you see `TypeError: Cannot read properties of undefined (reading 'forEach')` and your reaction is "TypeError, I don't know what that means," so you start randomly inspecting code. The message literally told you: something was undefined, and you tried to call .forEach on it — which means you expected an array and got undefined.
Fix: read the message word by word. Error messages are generated programmatically and are structured. The type tells you the category. The message is a template filled with the specific value and property name involved. Treat it as code, not prose.

---

## Terms Used

- **Stack trace**: The serialized record of the call stack at the moment an unhandled exception was raised. Lists every function currently executing, from the most recently called (top) to the outermost entry point (bottom), with file names and line numbers.

- **Call stack / stack frame**: The call stack is the runtime's live record of which functions are currently executing and in what order they called each other. Each entry in that list is a frame — it holds the function name, the current line of execution within that function, and local variable state.

- **Exception / exception type**: An exception is a signal raised by the runtime or by code to indicate that something went wrong and normal execution cannot continue. The exception type (e.g., KeyError, TypeError, NullPointerException) is the category of that signal. Different types indicate different families of upstream defect.

- **Unhandled rejection**: In JavaScript and other async-capable languages, a Promise that fails (rejects) without any .catch handler or try/catch around its await site produces an unhandled rejection. The runtime typically logs this as an error and, in recent Node.js versions, exits the process. The actual cause is usually in the inner error attached to the rejection.

- **Exit code**: An integer returned by a process to its parent when it terminates. By convention, 0 means success; any other value means failure. Specific non-zero values carry meaning (e.g., 137 typically means the process was killed by the OS, often due to memory exhaustion). Exit codes are the primary communication channel between processes in shell scripts and CI pipelines.

- **Logs (structured vs. unstructured)**: Log output is text your program emits during execution to describe what it is doing and what state it is in. Unstructured logs are plain prose lines. Structured logs are machine-readable records (often JSON) with explicit fields for timestamp, severity level, message, and arbitrary context. Both are valuable as pre-existing evidence; structured logs are easier to search and filter.

- **Print / debug statement**: A line of code added temporarily to emit the value of a variable or the fact that execution reached a particular point. A legitimate debugging tool when used deliberately — one statement, one question, removed after use.

- **Symptom**: The observable failure — the error message, the wrong output, the crash. Distinct from the cause, which is the defect in the code that produced the symptom. Symptoms can be far downstream from causes.

---

## Going Deeper

**Read:**
The Python documentation on exceptions and tracebacks is a good reference for reading Python-specific trace formats. Node.js documentation on the Error object explains how stack traces are generated in V8. For Java, understanding the difference between checked and unchecked exceptions helps you predict what the runtime will surface automatically versus what you need to catch and log explicitly.

**Practice:**
Take the last three bugs you fixed. For each one, go back and look at the original error output. How much of the diagnosis was already in the stack trace and logs before you changed anything? Annotate each trace using the four-marker template from the artifact section. Notice whether you read the evidence in order or went straight to code.

Take a project with a test suite and deliberately introduce a bug — comment out a database field initialization, or return None from a function that should return a list. Run the tests, read the output, and practice annotating the trace before looking at the failing test or the change you made.

**Bridge to Rung 3:**
The evidence you have just read tells you what happened and where the fault region likely is. But reading the evidence is passive — you are working with whatever the system happened to produce during whatever run triggered the error. The next rung teaches you a discipline that gives you far more control: refuse to debug what you can't reliably trigger. Rung 3 — Reproduce First, Always — turns a vague, one-time error report into a minimal, deterministic reproduction case you can trigger at will, confirm is fixed, and leave as a regression test. The stack trace tells you the "what." The reproduction case gives you the "when and under what conditions," which is what you need to investigate systematically and to verify that your fix actually worked.
