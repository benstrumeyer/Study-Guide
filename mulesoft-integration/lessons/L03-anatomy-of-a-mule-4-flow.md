# Anatomy of a Mule 4 Application

> Sources, the Mule event (payload, attributes, variables), processors, flow structure and routers — plus the two current first-party IDEs.

**Tier:** Novice  ·  **Lesson handle:** Build a three-processor flow (listener → set variable → transform) and, at each step, write down what payload, attributes and vars contain. Then deliberately break it: reference the original request body *after* a Transform and observe the failure. Fix it with a variable.

---

## Intuition

Picture a single manila folder moving down an assembly line. At the start of the line, a clerk drops something into the folder — a form that just arrived, a scanned receipt, a customer's order — and clips a cover sheet on top of it that says who it came from, what time it arrived, and by what method. That folder is now the *one thing* traveling down the line. It is not copied. It is not split into three separate folders that somehow stay in sync. There is exactly one folder, and every station on the line receives it, does something to it, and passes it to the next station.

Some stations replace the contents of the folder outright — they pull out the original form and staple in a summary instead. Some stations only read the cover sheet without touching the contents. And some stations, if they're smart, take a sticky note, write something down on it, and stick it to the *inside of the folder cover* — not mixed in with the contents — so that even after three more stations replace the contents four times over, that sticky note is still there when someone finally needs it.

That's the entire mental model of a Mule 4 application. The folder is the **Mule event**. The contents are the **payload**. The cover sheet is **attributes** — metadata about where this thing came from. The sticky notes are **variables** — things you decided to remember, on purpose, because you knew the contents were going to get replaced later. And each station on the assembly line is a **processor**: something that takes the folder, does one job, and hands back a folder — usually the same folder, often with different contents.

Once this clicks, roughly ninety percent of "why is my data missing" confusion in Mule evaporates, because the answer is almost always: a processor replaced the payload, and you didn't stash what you needed in a variable first.

---

## What's actually happening

### The Mule event: one thing, three compartments

Every flow starts when a **source** — the component sitting at the very front of a flow — receives or triggers on something from the outside world and constructs a **Mule event**. Common sources: an **HTTP Listener** (waits for an incoming HTTP request), a **Scheduler** (fires on a time-based trigger, with nothing arriving from outside), a **JMS consumer** (receives a message off a queue), or a **file watcher / directory listener** (fires when a file appears or changes on disk or SFTP).

Whichever source it is, the event it constructs has three named compartments, and you should be able to name all three without hesitating:

- **`payload`** — the actual data. If the source is an HTTP Listener, the payload starts out as the request body. If it's a file watcher, the payload starts out as the file's contents (often as a stream). This is the compartment that gets replaced constantly as the event flows through processors.
- **`attributes`** — metadata *about* the payload and about how it arrived. For an HTTP Listener this includes the HTTP method, the request headers, query parameters, and the URI path. For a file source it includes things like the filename, size, and timestamp. Attributes describe the payload; they are not the payload itself, and most processors leave them alone unless the processor's whole job is to change transport-level detail.
- **`variables`** (referred to as `vars` in DataWeave expressions) — a bucket of values that exist because *you* put them there with a **Set Variable** processor or inside a Transform's header. Nothing populates variables automatically. They exist purely because you, the flow author, decided a value was worth remembering past the point where the payload would otherwise overwrite or discard it.

The event is a single unit that carries all three compartments together as it moves. There is no separate "inbound event" and "outbound event" the way older, end-of-life Mule versions modeled it — in Mule 4 there is one event, and it flows forward through the whole chain of processors in a flow.

### Processors: take an event, return an event

A **processor** is any single step in a flow — a connector operation, a Transform Message component, a Set Variable, a Logger, a Choice router. The uniform contract across every processor in Mule 4 is: **it receives a Mule event and it returns a Mule event.** That's the whole interface. What differs between processors is what they do to the event's compartments before returning it.

Most processors that do real work — a Transform Message component, a Database connector's Select operation, an HTTP Request to call another API — **replace the payload**. The old payload is gone from the event once that processor finishes; the new payload (the transform's output, the query's result set, the downstream response body) is what the next processor sees.

This is exactly why the beginner question "where did my data go?" comes up so often, and exactly why variables exist as a concept. If you need the original request body three processors later, after a Transform has already replaced the payload twice, the only way to still have it is if you deliberately copied it into a variable *before* it got overwritten. Attributes tend to survive longer than the payload because fewer processors touch them, but even attributes can be replaced by a processor whose job is specifically to reshape transport metadata (an HTTP Request processor, for instance, produces new attributes describing the response it got back).

Some processors don't replace the payload at all — a **Logger** just reads whatever is currently in the event and writes it to the log, then passes the same event through unchanged. A **Set Variable** processor adds or updates one entry in `vars` and otherwise leaves payload and attributes untouched. Knowing which category a given processor falls into — "replaces the payload" versus "reads without replacing" — is a habit worth building deliberately as you learn each new connector or component.

### Flow structure: flows, subflows, and private flows

A Mule application is a set of **flows**, and there are three distinct structural shapes worth telling apart, because they differ in two things that matter constantly: whether they have their own error handling, and how they're invoked.

**Flows** are the top-level unit and the only one that begins with a **source**. A flow with an HTTP Listener as its source is what makes an endpoint exist at all. A flow can have its own error handler, which governs everything that happens inside it, including inside any subflow or private flow it calls (unless that called flow catches the error itself first).

**Subflows** have no source of their own. They're invoked inline via **Flow Reference**, execute synchronously as part of the calling flow, and — this is the detail worth committing to memory — they have **no error handling of their own**. Any error raised while executing inside a subflow is handled by whatever error handler belongs to the flow that called it. Think of a subflow as a named, reusable chunk of processors you're pasting inline — it inherits the calling context completely, including its error handling.

**Private flows** also have no source and are also invoked via Flow Reference, but unlike subflows, a private flow **can have its own error handler**. If a private flow defines one, errors raised inside it are caught there first, and the calling flow only sees whatever the private flow's handler decides to let escape (or nothing at all, if the handler resolves it). Use a private flow instead of a subflow specifically when you want that unit of logic to own its own error-handling decisions rather than always deferring to whoever calls it.

The practical decision rule: reach for a subflow when you're just factoring out repeated processors and want the caller to remain fully in charge of failure handling. Reach for a private flow when the logic you're extracting has a failure mode that should be handled locally, regardless of who calls it.

### Routers: four shapes for the same problem

Once an event exists, you frequently need to decide what path it takes next, or process a collection of things inside it. Mule 4 gives you a small, fixed set of router shapes:

- **Choice** — a conditional branch. Exactly one route executes, chosen by evaluating conditions on each `when` branch in order (each condition is a DataWeave expression), with an optional `otherwise` fallback if nothing matches. This is an if/else-if/else for flows.
- **Scatter-Gather** — parallel fan-out. The same incoming event is sent to every configured route simultaneously, each route runs independently, and Scatter-Gather waits for all of them and joins the results into a single event whose payload is a collection of each route's outcome. Use this when you need several independent things to happen concurrently and you need all of their results before continuing — for example, calling three unrelated System APIs to assemble one aggregate response.
- **For Each** — iterates a collection in the payload, running the enclosed processors once per item, sequentially, one item at a time.
- **Parallel For Each** — the same iteration semantics as For Each, but items are processed concurrently instead of one after another, which trades sequential guarantees for throughput.

Choosing between these is a shape question: branch on a condition (Choice), fan out to different *kinds* of work that all need to finish (Scatter-Gather), or iterate over a *collection* of same-kind items (For Each / Parallel For Each). Reaching for the wrong shape is a common early mistake — using Choice to loop, for instance, or using Scatter-Gather when what you actually have is a collection to iterate.

### One expression language, everywhere

Every condition inside a Choice `when`, every value you compute for a Set Variable, and every transformation inside a Transform Message component is written in the same language: **DataWeave**. There is exactly one expression language in Mule 4 — this is a deliberate simplification over the end-of-life Mule 3 model, which used a separate expression language (MEL) for conditions and variables, and something closer to a mapping GUI for transformations. In Mule 4, `payload`, `attributes`, and `vars` are all things you reference directly inside DataWeave expressions, in a Choice condition exactly as much as inside a Transform. That unification is precisely why the next lesson in this ladder treats DataWeave as a full language rather than a transform-only tool — the same skill applies everywhere in a flow.

### The tooling picture, corrected

A lot of material about Mule tooling online is stale, so it's worth being precise about what's current as of August 2026.

**Anypoint Studio** is the original, Eclipse-based desktop IDE for building Mule applications. It is still shipping and still supported — the current release is **7.27.0** (July 23, 2026), it requires **JDK 17**, it bundles a Mule 4.12.x runtime, and applications built in it can target runtimes across the 4.6.x–4.12.x range. Studio has **not** been announced as retiring or being replaced on any timeline.

**Anypoint Code Builder (ACB)** is the newer IDE, built on VS Code and delivered as the **Anypoint Extension Pack** (current release **1.24.1**, Aug 6, 2026). MuleSoft positions ACB as the go-forward primary IDE — where new capability tends to land first — but that is a stated positioning, not a statement that Studio is being sunset.

One thing genuinely is being retired: ACB originally offered a browser-hosted **Cloud IDE (Beta)** — open a Mule project entirely inside a browser tab, no local install. That Cloud IDE beta's last day of access is **August 30, 2026**, with formal retirement the following day. So in practice, when people say "Anypoint Code Builder" going forward, they mean the **desktop VS Code extension** form, not a browser experience. Both Studio (desktop, Eclipse-based) and ACB (desktop, VS Code–based) are current, supported, first-party options; neither has an announced end date.

---

## The workflow (copy this)

This walks you through building the exact flow described in the lesson handle, then deliberately breaking it, so the "vars exist because payload gets replaced" lesson is something you've seen fail with your own eyes, not just read about.

### Step 1 — Lay out the flow shape

In either Anypoint Studio or Anypoint Code Builder, create a new Mule project and lay out a flow with exactly three processors after the source:

```
HTTP Listener (source)
  → Set Variable
  → Transform Message
```

Configure the HTTP Listener on any path, e.g. `/orders`, method `POST`.

### Step 2 — Set a variable from the incoming payload

Add a **Set Variable** processor immediately after the listener. Configure it to capture something from the original request before anything downstream can replace it — for example, name the variable `originalBody` and set its value to the incoming `payload`.

At this point in the flow, if you were to log the event, you'd see:

- `payload` — the raw JSON (or whatever body) the client sent
- `attributes` — HTTP method `POST`, headers, the `/orders` path, any query params
- `vars.originalBody` — a copy of that same payload, now safely stashed

### Step 3 — Add a Transform that replaces the payload

Add a **Transform Message** component after the Set Variable. Write a DataWeave script that produces something different from the input — for example, reshape the incoming order into a summary object with just a couple of fields. This is the processor that will overwrite `payload`.

After this processor runs, the event now looks like:

- `payload` — the Transform's output (the reshaped summary), **not** the original request body
- `attributes` — unchanged, still describing the original HTTP request
- `vars.originalBody` — still there, untouched, still holding the original request body

### Step 4 — Confirm the payload is gone but the variable survived

Add a **Logger** after the Transform and log three expressions: `payload`, `attributes.method`, and `vars.originalBody`. Run the flow with a test request. Observe:

- `payload` prints the *transformed* summary, not the original request
- `attributes.method` still correctly prints `POST` — attributes rode along untouched
- `vars.originalBody` still prints the *original* request body, because you deliberately stashed it in Step 2

This is the whole lesson made concrete: the payload got replaced exactly once (by the Transform), and the only reason the original data still exists anywhere in the event is that you copied it into a variable before that replacement happened.

### Step 5 — Deliberately break it

Now remove (or comment out) the Set Variable processor from Step 2, so the flow is just:

```
HTTP Listener (source)
  → Transform Message
```

In the Transform's DataWeave script, write an expression that tries to reference the *original* request body — something that assumes `payload` still looks like the incoming order, when in fact by the time this same Transform runs, `payload` **is** the incoming order (this particular Transform is the one that changes it). To really see the failure, add a **second** Transform Message after the first one, and inside that second Transform's script, try to reference a field that only existed on the *original* request body — for example `payload.customerEmail` — when the first Transform's output no longer includes that field.

Run it. You'll get an error (or a `null` where you expected a real value) from the second Transform, because by the time it runs, `payload` has already been replaced by the first Transform's output, and the original field is simply not there anymore. There is no way to recover it at that point — it isn't hiding somewhere else in the event; it's gone.

### Step 6 — Fix it with a variable

Put the Set Variable processor back, immediately after the HTTP Listener and before the first Transform, capturing `payload` into `vars.originalBody` exactly as in Step 2. Then change the second Transform's script to reference `vars.originalBody.customerEmail` instead of `payload.customerEmail`. Run it again — now it resolves correctly, because you captured the value before the first Transform had a chance to overwrite it.

---

## Produce the artifact

By the end of the workflow above you should have a small Mule flow with this shape, and you should be able to describe, in your own words, the state of `payload` / `attributes` / `vars` at each numbered point:

```
HTTP Listener (source)                    [1]
  → Set Variable (originalBody = payload) [2]
  → Transform Message (reshapes payload)  [3]
  → Transform Message (uses originalBody) [4]
  → Logger
```

- **[1]** — `payload` = raw request body. `attributes` = HTTP method/headers/path. `vars` = empty.
- **[2]** — `payload` unchanged. `attributes` unchanged. `vars.originalBody` now holds a copy of the original payload.
- **[3]** — `payload` = the first Transform's output (replaced). `attributes` unchanged. `vars.originalBody` still holds the original.
- **[4]** — `payload` = the second Transform's output, built using `vars.originalBody.customerEmail`, which resolves correctly because it never depended on `payload` still holding the original shape.

Keep a written note (even a comment block at the top of the flow XML, or a scratch file) stating, in one sentence per step, what each compartment holds. That habit — narrating payload/attributes/vars at every processor boundary — is the single most useful debugging discipline in Mule 4, and it's worth doing by hand a few times before you trust yourself to do it in your head.

---

## Pitfalls

### Pitfall 1 — Assuming the payload survives a Transform

**Symptom:** A field that was clearly present in the incoming request throws a null-reference-style error, or evaluates to `null`, two or three processors later.

**Why:** A Transform Message component (or any processor whose job is to reshape data — a connector's response, a mapping step) replaces `payload` with its output. The old payload is not merged with the new one; it's gone. If nothing captured the value you needed before that processor ran, it is not recoverable from anywhere else in the event.

**Fix:** Add a Set Variable *before* the processor that will replace the payload, capturing whatever piece of the original data you'll need later. Reference the variable, not the payload, downstream.

---

### Pitfall 2 — Treating attributes as if they're part of the payload

**Symptom:** A DataWeave expression like `payload.method` or `payload.headers` fails, even though the flow clearly has HTTP method and header information available somewhere.

**Why:** Transport-level metadata — HTTP method, headers, query params, filename, and so on — lives in `attributes`, not `payload`. They are two separate compartments of the same event; conflating them is a very common first-week mistake.

**Fix:** Use `attributes.method`, `attributes.headers`, `attributes.queryParams`, etc. Get in the habit of asking "is this data, or is this metadata about the data" before you write the selector.

---

### Pitfall 3 — Putting logic in a subflow that needs its own error handling

**Symptom:** An error inside what you thought was an isolated, reusable chunk of logic ends up being handled by (or crashing) a completely unrelated calling flow, in a way that seems to skip whatever local error handling you expected.

**Why:** Subflows have no error handling of their own by definition — every error raised inside a subflow propagates straight to whatever error handler belongs to the flow that called it via Flow Reference. If you expected the reusable chunk to catch its own errors, a subflow cannot do that.

**Fix:** If the extracted logic needs to own its own failure handling regardless of caller, make it a **private flow** instead of a subflow, and attach an error handler to the private flow itself.

---

### Pitfall 4 — Using Choice to iterate, or For Each to branch

**Symptom:** A router configuration that technically runs but produces confusing, hard-to-follow flow logic — for example, a Choice router with a `when` branch per item in a small fixed list, manually duplicated, instead of a loop.

**Why:** Each router shape answers a different question. Choice answers "which single path, based on a condition." For Each / Parallel For Each answer "run this once per item in a collection." Scatter-Gather answers "run these independent things concurrently and wait for all of them." Reaching for the wrong shape usually still runs, but produces flows that don't match the actual problem and are painful to extend.

**Fix:** Before placing a router, name the actual question you're answering — "which one" (Choice), "each of these" (For Each), or "all of these, at once" (Scatter-Gather) — and pick the router that matches that question literally.

---

### Pitfall 5 — Confusing Scatter-Gather's parallelism with Parallel For Each's

**Symptom:** Expecting Scatter-Gather to iterate a collection, or expecting Parallel For Each to run structurally different branches of logic side by side.

**Why:** Scatter-Gather fans the *same event* out to a fixed, statically configured set of different routes and joins their distinct results. Parallel For Each iterates *one collection*, running the *same* enclosed logic once per item, concurrently. They both involve concurrency, but one is "different work, same input" and the other is "same work, different inputs."

**Fix:** If you have a known, fixed set of different things to do concurrently (call System API A, call System API B, call System API C), use Scatter-Gather. If you have a collection of same-shaped items and need to do the same processing to each one concurrently, use Parallel For Each.

---

### Pitfall 6 — Writing conditions and expecting a different expression language

**Symptom:** Trying to write a Choice condition or a Set Variable value using syntax that isn't valid DataWeave — most often, syntax remembered from an older tutorial that used Mule 3's separate expression language (MEL) for exactly this kind of thing.

**Why:** Mule 4 uses DataWeave as its single expression language everywhere an expression is needed — Choice conditions, variable values, Transform bodies, connector configuration fields marked as expressions. There is no separate condition-only language anymore. Any tutorial written for MEL, or any tutorial showing separate "inbound properties" and "outbound properties," is describing the end-of-life Mule 3 model and does not apply.

**Fix:** Wherever an expression is expected in Mule 4, write it as DataWeave. If a piece of reference material shows MEL-flavored syntax or talks about inbound/outbound properties, treat it as describing a different, unsupported product generation.

---

### Pitfall 7 — Assuming Anypoint Code Builder means "in the browser"

**Symptom:** Looking for a browser-based way to build a Mule project because you recall Anypoint Code Builder having a Cloud IDE option.

**Why:** ACB's browser-hosted Cloud IDE (Beta) is being retired — last day of access August 30, 2026, formal retirement the day after. The surviving, current form of ACB is the desktop VS Code extension (the Anypoint Extension Pack), not a browser tab.

**Fix:** Install the Anypoint Extension Pack into a local VS Code install if you want to use ACB. Do not plan around a browser-only workflow.

---

## Terms used

**Mule event**
The single unit that travels through a flow, created by a source. Carries `payload`, `attributes`, and `variables` together as it passes from processor to processor.

**payload**
The data compartment of a Mule event — the thing most processors read from and, if they do transformation work, replace.

**attributes**
The metadata compartment of a Mule event — information describing where the payload came from and how (HTTP method, headers, query params, filename, and similar). Set by the source; mostly untouched by downstream processors unless a processor's specific job is to produce new transport-level metadata.

**variables (`vars`)**
A compartment you populate yourself, explicitly, using a Set Variable processor or a Transform's header. Nothing is placed here automatically; anything you'll need after a processor is going to replace the payload belongs here.

**source**
The component at the start of a flow that creates the Mule event — an HTTP Listener, a Scheduler, a JMS consumer, a file watcher, or similar. Only top-level flows have a source; subflows and private flows do not.

**processor**
Any single step in a flow. Receives a Mule event, returns a Mule event. Includes connector operations, Transform Message, Set Variable, Logger, and routers.

**flow**
A top-level Mule application unit that begins with a source. Can have its own error handler.

**subflow**
A source-less, inline chunk of processors invoked via Flow Reference. Runs synchronously as part of the calling flow and has no error handling of its own — errors inside it are handled by the calling flow's error handler.

**private flow**
A source-less chunk of processors invoked via Flow Reference, like a subflow, but capable of having its own error handler, letting it own its own failure handling independent of whatever calls it.

**Flow Reference**
The component used to invoke a subflow or private flow from within another flow.

**Choice**
A router that evaluates conditions on ordered `when` branches (each a DataWeave expression) and executes exactly one matching route, with an optional `otherwise` fallback.

**Scatter-Gather**
A router that sends the same incoming event to multiple configured routes in parallel, waits for all of them, and joins their results into one event.

**For Each**
A router that iterates a collection in the payload, running its enclosed processors once per item, sequentially.

**Parallel For Each**
Like For Each, but processes items concurrently instead of sequentially.

**DataWeave**
Mule 4's single expression language, used for every condition, variable value, and transformation. Covered as a full language in the next lesson.

**Anypoint Studio**
The Eclipse-based desktop IDE for Mule development. Still shipping and supported (7.27.0, July 2026), requires JDK 17, bundles a Mule 4.12.x runtime, targets 4.6.x–4.12.x.

**Anypoint Code Builder (ACB)**
The VS Code–based IDE for Mule development, delivered as the Anypoint Extension Pack. Positioned by MuleSoft as the go-forward primary IDE. Its browser-hosted Cloud IDE (Beta) is being retired (last access Aug 30, 2026); the surviving current form is the desktop VS Code extension.

---

## Going deeper

### What to study next

Now that you can name what travels through a flow (the event, with its three compartments) and how a flow is structured (sources, subflows, private flows, routers), the natural next question is: what actually goes *inside* the Transform Message component, and inside every Choice condition and Set Variable value? The answer, as this lesson kept flagging, is DataWeave — and L04 treats it as the full functional language it is, rather than the drag-and-drop mapping surface it's easy to mistake it for. You'll cover the header/body structure, selectors, higher-order functions like `map` and `filter`, user-defined functions, and the canonical internal model that makes format conversion (JSON to XML, CSV to JSON) a single skill rather than a list of separate tricks.

### A concrete exercise before moving on

Take the flow you built in the workflow above and add one more wrinkle: change the Set Variable to capture not the whole payload, but a computed value derived from it (for example, a correlation ID built from a header plus a timestamp). Then trace, on paper, exactly which compartment that value lives in and why it wasn't safe to leave it in the payload. This is small, but it's the exact reflex — "this value will be needed later; the payload is about to change; put it in a variable now" — that the rest of this ladder assumes you have automatically.

### Bridge to L04

L03 gave you the nouns: event, payload, attributes, variables, processor, flow, subflow, private flow, router. L04 gives you the one language that reads and writes all of them — DataWeave — and shows you why the Transform Message component's drag-and-drop surface is just an editor sitting on top of real source code, not a separate, simpler tool.
