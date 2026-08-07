# Electron — Desktop Apps with Web Tech: Debugging at Staff Level

> A two-process app fails in ways neither a web engineer nor a backend engineer expects — here is how to triage, localize, and corner the bugs that live in the seams.

The thing that makes Electron debugging its own discipline is the seam. You are not debugging a web page and you are not debugging a Node service — you are debugging two runtimes and the IPC wire between them, and the hardest bugs live *in the wire* or *at the boundary*, where neither side's tools can see the whole picture. A staff engineer's edge here is almost entirely about knowing, fast, which of three places a bug lives — renderer, main, or the boundary — and refusing to debug the wrong one. Everything below is in service of that localization.

This assumes the vocabulary of [the concepts ladder](./concepts.md) and the instruments in [tools.md](./tools.md).

## How this layer fails

The characteristic failure modes of an Electron app are not the failure modes of a website. Learn to recognize these on sight:

- **Boundary/contract failures.** The renderer calls a channel and nothing comes back — because the channel name is misspelled (a `send` with no listener vanishes silently), the payload shape drifted (`{userId}` sent, `{id}` read), or a value didn't survive serialization across the `contextBridge` (functions, class instances, and some objects arrive as stripped clones or `undefined`). These look like renderer bugs but live on the wire.

- **Main-thread starvation.** Any synchronous heavy work on the main process — a sync filesystem read, a big `require`, a tight loop, JSON-parsing a huge file — freezes *every* renderer at once, because they all depend on main. The symptom is "the whole app locked up," and it points at main even though the user experienced it as frozen UI.

- **Process-count / lifecycle bugs.** Windows created before `app` is `ready`, quit logic that fires on the wrong platform (`window-all-closed` should not kill the app on macOS but should elsewhere), or windows that are closed but whose `webContents` and listeners leak. These manifest as "no window appears," "app won't quit," or slow memory growth over a long session.

- **Security-config-as-bug.** A CSP that silently blocks your own bundle (blank window), `contextIsolation` interactions that make preload values arrive `undefined` in the page, or navigation handlers that block a link you meant to allow. The app looks broken; it's actually the cage working as configured.

- **Dev-only vs packaged-only bugs.** Code that resolves assets from a dev-relative path, a native module that wasn't rebuilt for the target, files expected outside the asar archive — all fine in `npm start`, all broken once installed. The bug exists only in the artifact.

- **Cross-platform divergence.** Path separators, permission models, `userData` locations, menu roles, tray behavior, and signing/notarization differ per OS. A flow that works on your machine fails on another OS in ways your machine can never reproduce.

- **Native / sub-JS crashes.** The app exits with no JS error because the crash happened in a native module or Chromium core, below where your breakpoints and try/catch live. Logs may not even flush.

## The triage sequence

The first fifteen minutes are about *localization, not diagnosis*. You are answering one question — renderer, main, or boundary? — and each step is chosen to cut that question down fast.

**First: reproduce and note which process shows the symptom.** Is there a visible renderer symptom (error, blank page, broken UI) or not? A symptom *in the window* sends you to renderer DevTools. *No visible symptom but wrong behavior*, a hang, or a crash with no window sends you to main. This first fork saves you from the most common time-sink: debugging the renderer for a main-process bug.

**Second: if the renderer is merely *waiting*, jump the boundary immediately.** A pending promise on `window.api` is not a renderer bug — the renderer has done its job and is waiting on main. Do not read renderer code. Attach to main and breakpoint the target `ipcMain.handle`. The next observation — handler hit or not hit — splits the entire problem in half.

**Third: check whether the main thread is blocked.** If the *whole app* froze (nothing responds, not just one interaction), attach to main and pause. If the pause lands in a synchronous call, you're done localizing — the stack names the blocker. This is third only because it's a specific pattern; when the symptom is total freeze, promote it to first.

The *why* of this order: you look at the cheapest, most decisive signal first. "Which process shows the symptom" is free and eliminates half the codebase. "Is the renderer waiting" is one glance and eliminates the renderer. "Is main blocked" is one pause and names the culprit. You spend expensive step-through debugging only after the cheap signals have cornered the process.

## Localizing the fault

Bisection in Electron is about cutting *across the boundary*, not through call stacks.

- **Bisect at the IPC seam.** For any round-trip bug, the boundary is the natural midpoint. Log or breakpoint at three points: renderer-before-send, main-on-arrival, main-before-reply (and renderer-on-receive). Whichever gap the message dies in tells you which half to keep. This one cut turns "somewhere in a round-trip" into "it arrived but never returned" — a main-side handler bug — or "it never arrived" — a wire/registration bug.

- **Bisect by process, using per-process metrics.** For performance or memory, read the process inspector to attribute the cost to main or a specific renderer *before* profiling. You've halved the search space (which process) before opening a single flame chart or heap snapshot.

- **Bisect dev vs packaged.** For "works in dev, broken installed," the boundary is the build itself. Anything that reproduces in `npm start` is a logic bug; anything that appears *only* in the packaged app is a path, asar, native-rebuild, or signing bug. Reproduce in both to place the fault on the correct side of the build line — don't debug packaged-only symptoms in your dev checkout.

- **Bisect by configuration.** For security-config bugs, toggle one hardening setting at a time (or read the CSP violation / security warning, which names the exact resource). A blank window that fills in when you relax the CSP localizes the fault to the policy in one step, without touching app code.

- **Bisect by platform.** When a bug is reported on one OS and not another, the divergence *is* the clue. The differing behavior points straight at the platform-specific surface — paths, permissions, menu roles, signing — rather than your shared logic.

## The hard bugs

**The vanishing IPC message (silent channel mismatch).** A `send` to a channel no one listens on, or an `invoke` to a handler that isn't registered, produces no error — just silence or a promise that never resolves. It's a heisenbug of omission. **How to corner it:** instrument both ends of the channel so "sent" and "received" are separate log lines with a shared request id. The absence of the "received" line *is* the diagnosis. Never debug this by reading code hoping to spot the typo; make the wire observable and let the missing line point at it.

**The main-thread freeze that only bites big inputs.** Synchronous work on main is invisible until the input is large enough to matter — a small config file parses instantly, a large one freezes the app. It passes every dev test and fails in the field. **How to corner it:** when the whole app hangs, attach to main and *pause* (don't wait for a breakpoint — you don't know where it is). The pause lands inside the blocking call. The fix is architectural: move the work off main to a utility or worker process, then confirm with per-process metrics that the main-thread stall is gone.

**The leaked window / listener.** A secondary window is "closed" but its `webContents`, its `webContents.send` subscribers, or listeners registered against it are still retained, so memory climbs across a long session — exactly the sessions desktop users have. It never shows up in a quick test. **How to corner it:** heap-snapshot, open/close the suspect window several times, snapshot again, and diff retained sets. Monotonic growth of window-related objects or detached listeners is the signature. The fix is disciplined teardown of every subscription when a window goes away.

**The serialization ghost.** A value looks correct on the renderer, is "passed" across `contextBridge` or IPC, and arrives as `undefined`, a stripped clone missing its methods, or a plain object where a class instance was expected — because context isolation and IPC only pass structured-cloneable data between separate JS worlds. The downstream failure appears far from the crossing. **How to corner it:** breakpoint on *both* sides of the seam and compare the value before and after. Debugging only the failure site is a trap — the corruption happened at the boundary, upstream of where it hurts.

**The packaged-only path bug.** Every file operation works in dev and fails once installed, because a path was resolved relative to the dev checkout or expected to sit outside the asar archive. Your dev machine can *never* reproduce it. **How to corner it:** install and launch the packaged build on a clean machine and log the *resolved* path string of every file operation (not the template — the actual string). The log shows the path pointing somewhere that doesn't exist in the artifact, which names the fix directly.

## False trails

These symptoms reliably send people at the wrong cause. Recognizing them is a staff-level time-saver.

- **A pending renderer promise looks like a renderer bug.** It almost never is. The renderer did its job and is waiting on main. Debugging the renderer here burns time on the innocent process — jump to main.

- **A blank window looks like a layout or bundler bug.** After any hardening change, it's far more often a CSP that silently blocked your own script or style. Read the violation log before touching HTML or the bundler.

- **"The whole app is slow" looks like a renderer performance problem.** If the freeze is *total* (nothing responds), it's main-thread starvation, not renderer jank. Renderer profiling will show a bored renderer waiting on a blocked main.

- **A crash with no error looks like "no information."** It's information: a JS-level error would have been catchable, so silence points *below* JS — a native module or Chromium-core crash. Stop grepping your JS; go to crash reports.

- **An `undefined` at the use site looks like a bug where it's used.** With a boundary in play, `undefined` frequently means a value failed to survive serialization at a crossing far upstream. The use site is the victim, not the crime scene.

- **"It works on my machine" is doubly treacherous here** because dev-vs-packaged *and* cross-platform both hide behind it. Your machine cannot reproduce a packaged-path bug or an other-OS bug no matter how carefully you look — reproduce on the artifact, on the platform.

## When to stop debugging

Staff-level judgment is knowing when root-causing is the wrong use of the next hour. Because a desktop app is *installed on users' machines*, you cannot hot-patch a running fleet — every fix ships as an update — so stabilizing fast is often worth more than understanding fully in the moment.

**Mitigate first when:** users are actively broken and you have a lever that stops the bleeding without full understanding. For a bad release that crashes or corrupts, the fastest lever is your update pipeline — halt the rollout so no *new* users are hit, and if the release is truly harmful, ship a rollback build through the same auto-update channel that shipped the break. A staged/percentage rollout is exactly what turns a total incident into a contained one; if you have it, use it, and if you don't, this incident is the argument for adding it (see [L09: auto-update pipeline](./lessons/L09-auto-update-pipeline.md)). For a config-driven break, a server-controlled flag that disables the broken path beats a code fix you have to ship.

**Rollback over root-cause when:** the previous version was healthy, the regression is fresh, and the blast radius grows with every minute. Reverting to the last-good signed build restores users now and lets you root-cause at leisure on a branch. The signed-artifact + auto-update machinery exists precisely so that "go back to what worked" is a button, not a fire drill.

**Preserve evidence while you stabilize.** The mistake is stabilizing in a way that destroys the crime scene. Before you roll back or wipe a user's broken state: pull the main-process log file and any crash reports *first* — those are the only witnesses to a field bug you can't reproduce. Capture the exact broken version and the resolved paths/state it left behind. If you disable a feature with a flag, keep the code path intact so you can still reproduce it in a controlled build. The discipline is: stop the harm to users immediately, but never let mitigation delete the one artifact that lets you fix the root cause tomorrow. A rollback with the logs already saved is a win; a rollback that took the evidence with it just guarantees the bug comes back.

## See also

- [Tools](./tools.md) — the instruments each triage step depends on
- [Concepts ladder](./concepts.md) — the two-process, preload, and IPC model these tactics assume
- [../debugging/_index.md](../debugging/_index.md) — general systematic-debugging discipline
- [../incident-response/_index.md](../incident-response/_index.md) — mitigate-first, evidence-preservation, and rollback judgment
- [../threat-modeling/_index.md](../threat-modeling/_index.md) — the renderer-compromise adversary model behind the security-config failures above
