# Forms at Scale: Tools

> The staff engineer's instrument panel for forms — the instruments that answer "is my state the truth, is my validation honest, and is my typing fast?" without you having to guess.

A form's two promises — never let bad data through, never lose the user's work — both fail *invisibly*. Bad data slips past because a rule ran on the client and not the server; work vanishes because a re-render blew away focus or a draft never flushed. You cannot fix what you cannot see, and forms are unusually good at hiding their own failures behind a UI that *looks* fine. This page is the set of instruments a staff engineer keeps wired up so the form's internal truth — its [state](./concepts.md), its validity, its render behavior — is legible at a glance. None of these is exotic. The staff move is having them mounted *before* the bug report, not scrambling to add them after.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Form devtools** (react-hook-form Devtools, Formik state via React DevTools) | "What does the form *think* is true right now — values, dirty, touched, errors, isSubmitting?" | Any time on-screen state and your mental model disagree |
| **React DevTools Profiler** | "What re-rendered on that keystroke, and why?" | Rung 10 perf work; laggy typing; suspected [controlled-input](./lessons/L01-controlled-inputs.md) render storms |
| **Schema `.parse` / `.safeParse` in isolation** | "Does *the rule itself* accept this value, independent of the UI?" | Whenever an error is right/wrong but you can't tell if it's the rule or the wiring |
| **Network panel (XHR/fetch filter)** | "What did the client actually send, and what structured error came back?" | [Trust-boundary](./lessons/L05-mirrored-client-server-validation.md) and [async-validation](./lessons/L06-async-dependent-fields.md) bugs; 422 mapping |
| **Accessibility tree / axe / screen reader** | "Is this error *announced and associated*, or just painted red?" | Rung 7; before you call any form done |
| **`localStorage`/`IndexedDB` inspector (Application tab)** | "Is the autosaved draft actually there, and is it what I think?" | [Persistence](./lessons/L08-never-lose-user-work.md) bugs; draft didn't restore; stale draft |
| **Structured logs / telemetry on submit** | "Across all real users, where does submission actually fail?" | Prod-only failures; the bugs you can't reproduce locally |
| **`beforeunload` + navigation-guard tracing** | "Did we actually intercept the exit, or silently let work die?" | Unsaved-changes-guard regressions |

---

## Core tools, deeply

### Form-library devtools (the state X-ray)

**What it is.** A live panel that renders your form library's internal model: every field's current value, whether it's `dirty`, whether it's `touched`, its error, and the top-level flags (`isSubmitting`, `isValid`, `submitCount`). react-hook-form ships a dedicated `@hookform/devtools` panel; with Formik you read the same picture out of the Formik context node in React DevTools.

**How a staff engineer actually uses it.** Not to admire the happy path — to catch the *disagreement*. The tutorial opens it once to confirm values update. You keep it open and watch the metadata that never shows on screen: the field that renders clean but is secretly still `dirty` because your `reset` didn't carry the new initial values; the submit button that stays disabled because `isValid` is false over a field the user can't even see (a conditional field left mounted with a stale error). The panel is where you confirm that the *model* matches the *pixels* — and forms rot precisely in the gap between those two.

**Power move.** When a "controlled input won't update" bug lands, watch the panel *while* you type. If the value in the panel changes but the input doesn't, your render is broken (screen is downstream, [Rung 1](./lessons/L01-controlled-inputs.md)). If the input changes but the panel doesn't, your `onChange` isn't wired to state. That single observation splits the entire bug class in half in one keystroke.

**Blind spot.** It shows you what the *client* believes. It knows nothing about what the server will say, nothing about whether your schema is correct — only whether the form is holding the values you think it is. It will happily show a perfectly valid-looking form that the server rejects a second later.

### React DevTools Profiler (the re-render microscope)

**What it is.** A recorder that captures a commit and shows which components rendered, how long each took, and — with "why did this render" highlighting on — what triggered it (props, state, hooks, parent).

**How a staff engineer actually uses it.** This is the instrument for the famous [Rung 10](./lessons/L10-forms-at-scale-architecture.md) problem: a controlled 40-field form where every keystroke re-renders every field. You don't guess that's happening — you record one keystroke and *watch the whole tree light up*. The flamegraph makes the pathology undeniable and, more importantly, makes the *fix* measurable: after you move to field-level subscriptions or an uncontrolled model, you record the same keystroke and confirm only the edited field (and maybe an error node) commits. Perf work without this tool is superstition.

**Power move.** Turn on "Highlight updates when components render" for a live, ambient signal — type into the form and literally see the flashing spread across every field. It turns an abstract "re-render on every keystroke" sentence into a thing your eyes reject on sight, which is exactly the intuition you want when reviewing someone else's form.

**Blind spot.** It measures render *cost and cause*, not user-perceived latency end to end. A form can profile clean and still feel laggy because of a synchronous validation or a layout thrash the profiler doesn't attribute to React at all. It tells you *what rendered*, not *why the tab felt slow*.

### The schema, run in isolation (the rule under a clean light)

**What it is.** Your validation [schema](./lessons/L04-schema-driven-validation.md) — Zod, Yup, Valibot — invoked directly against a value, outside the form, in a test or a scratch REPL. `safeParse(value)` hands you back the structured result the form normally swallows.

**How a staff engineer actually uses it.** The single most clarifying move in a validation bug is to *separate the rule from the wiring*. When a field errors when it shouldn't (or the reverse), you don't debug the form — you feed the exact value straight to the schema and read the verdict. If the schema is wrong, you fix the rule and it's fixed everywhere it's shared (client, server, types). If the schema is right, the bug is in *timing* or *mapping* ([Rung 3](./lessons/L03-validation-timing-errors.md), [Rung 5](./lessons/L05-mirrored-client-server-validation.md)) and you stop looking at the rule entirely. Because the same schema runs on both sides of the [trust boundary](./concepts.md), a schema-level test is a claim about client *and* server at once.

**Power move.** Keep a table-driven test of `[value, expectValid]` pairs against the schema — the nasty ones: empty string vs whitespace, the almost-email `a@b`, the boundary length, the cross-field pair. This is your regression net for "valid" itself, and it runs in milliseconds without mounting a single component.

**Blind spot.** A green schema test says the rule is correct in the abstract. It says nothing about whether the form *feeds the schema the right shape* (coerced number vs string), *when* it runs, or whether server errors get *mapped back* to fields. The rule can be perfect and the form still broken around it.

### Network panel (the wire truth)

**What it is.** The browser's request inspector, filtered to XHR/fetch: request payloads, response bodies, status codes, and timing for every call your form makes.

**How a staff engineer actually uses it.** Two jobs. First, the [trust boundary](./lessons/L05-mirrored-client-server-validation.md): you read the *actual* request body to confirm the client sent what the model held, and you read the response — is that a real **422** with a structured per-field body, or a 500 the client is misrendering as a field error? Second, [async validation](./lessons/L06-async-dependent-fields.md): you watch the username-availability calls fire as you type and confirm the discipline is real — are requests debounced or is there one per keystroke, are stale ones cancelled, and — the killer — did an *earlier* slow response land *after* a later one and clobber the answer? The waterfall shows request order and completion order side by side, which is exactly the race you're hunting.

**Power move.** Throttle the network to "Slow 3G" and type into an async-validated field. Latency you'd never hit locally becomes routine, and the stale-response race that's invisible on localhost surfaces immediately — the out-of-order landing you were told to guard against becomes reproducible on demand.

**Blind spot.** It shows individual requests, not intent. It can't tell you the *right* debounce window or that you should have used an idempotency key — only that, this time, three requests went out. Correlating a doubled submit to a missing [idempotency key](./lessons/L09-wizards-files-submission.md) is your inference, not the panel's.

### The accessibility tree, axe, and an actual screen reader (the honesty check)

**What it is.** The accessibility tree (in browser devtools) shows how assistive tech *sees* your form: roles, names, states. `axe`-based auditors flag missing labels, orphaned errors, and invalid ARIA. And a real screen reader (VoiceOver, NVDA) tells you what a user is actually *told*.

**How a staff engineer actually uses it.** The premise of [Rung 7](./lessons/L07-accessible-errors-focus.md) is that red text is not an error message to a screen reader. The tree is where you verify the contract: does each input have a real associated name from its `<label>`, is the errored field marked `aria-invalid`, is the message tied via `aria-describedby` so it's read on focus, and does the dynamic error live in a live region so it's *announced* and not silently painted? Automated auditors catch the structural misses cheaply; but the staff engineer knows the auditor can't hear order and focus, so before shipping they tab through a failed submit with the screen reader on and confirm focus lands on the first invalid field (or the error summary) and that the announcement actually fires.

**Power move.** Trigger a failed submit with your eyes closed and only the screen reader on. If you can't find and fix the errors by ear, neither can your blind users — and you'll discover in ten seconds the things no automated pass reports: focus that goes nowhere, an error summary that isn't linked, a live region that announces the wrong thing.

**Blind spot.** Automated tools catch maybe half of real accessibility defects and *nothing* about whether the experience is sane — a form can pass axe clean and still strand a screen-reader user in a maze. The tree shows structure; only a human operating by keyboard and voice reveals whether the form actually *works*.

### Persistence inspectors (the draft is either there or it isn't)

**What it is.** The Application tab's view into `localStorage`, `sessionStorage`, and `IndexedDB` — the durable stores behind [autosave and drafts](./lessons/L08-never-lose-user-work.md).

**How a staff engineer actually uses it.** When a draft "didn't restore," the question is binary and the inspector answers it: is the draft *in the store or not*? If it's absent, your debounced autosave never flushed (or flushed after the crash) — a write-timing bug. If it's present but didn't load, your recovery/hydration path is broken — a read bug. Splitting there saves an hour. You also *read what's in the draft*, because the other half of Rung 8 is knowing what you must **never** persist: open the stored blob and confirm the password field and raw file bytes are *not* sitting in plaintext in localStorage where they don't belong.

**Power move.** Fill the form, watch the stored value update as autosave fires, then kill the tab mid-edit and reopen. This dry-runs the exact crash-recovery path users hit for real — and it's the fastest way to catch a debounce that saves too late to survive the very crash it exists to survive.

**Blind spot.** It shows the local tier only. It says nothing about the *server* draft, and nothing about the genuinely hard part — reconciling a local draft against a server copy that changed underneath it, or judging a draft too stale to trust. It confirms the bytes exist; it can't tell you they're still the right bytes.

### Submission telemetry (the only tool that sees prod)

**What it is.** Structured logging and error tracking wired around the [submission lifecycle](./lessons/L09-wizards-files-submission.md) — submit attempts, validation-failure reasons, server rejection codes, retry counts — aggregated across real users (Sentry, your logging stack).

**How a staff engineer actually uses it.** The most expensive form bugs are the ones you can't reproduce: submissions that fail for 3% of users on a device you don't own behind a network you can't simulate. Local instruments go dark here; telemetry is the only lens. You instrument the *funnel* — how many reach submit, how many get a client validation block (and on which field), how many hit a server 422 (and which rule), how many hit a 5xx, how many double-submit — so that when the "checkout is broken" report arrives you already have the distribution and can name the field and the failure mode instead of guessing.

**Power move.** Log the *reason* on every terminal outcome, not just success/failure — the specific field and rule that blocked submit. A month later, that turns "our signup form has drop-off" into "72% of failed submits die on the phone-number format rule," which is a one-line fix instead of a research project.

**Blind spot.** Telemetry tells you *that* and *where*, rarely *why* for a single user — it's a distribution, not a debugger. And it only sees what you instrumented; the failure mode you didn't think to log is invisible no matter how bad it gets. It points the flashlight; it doesn't decide where to aim.

---

## Choosing under pressure

**"The input won't update / feels read-only."** Form devtools *first*. Watch the internal value while you type: model changes but screen doesn't → broken render ([Rung 1](./lessons/L01-controlled-inputs.md)); screen changes but model doesn't → broken `onChange`. One keystroke halves the problem before you open a single file.

**"Validation is wrong — it errors when it shouldn't (or won't)."** Schema in isolation *first*. Feed the exact value to `safeParse`. Rule wrong → fix the schema (fixes client, server, and types at once). Rule right → the bug is timing ([Rung 3](./lessons/L03-validation-timing-errors.md)) or server-error mapping ([Rung 5](./lessons/L05-mirrored-client-server-validation.md)), and you stop staring at the rule.

**"Typing is laggy on the big form."** Profiler *first*, before touching any code. Record one keystroke; if the whole field tree commits, it's the [Rung 10](./lessons/L10-forms-at-scale-architecture.md) re-render storm and the fix is isolation (field-level subscriptions / uncontrolled). Never optimize a form by intuition — the profiler tells you whether you even have the problem you think you have.

**"It works locally but fails for some users in prod."** Telemetry *first* — local tools are blind here. Read the failure distribution to name the field and the mode (client block? 422? 5xx? double-submit?), *then* reproduce with the network panel throttled to match. Reaching for the debugger before the telemetry is searching for a needle without knowing the haystack.

---

## Setup that pays rent

The staff instinct is that **the incident is not the time to add logging.** Every instrument above is far more valuable mounted in advance than bolted on during a fire — so wire these before you need them:

- **Mount the form devtools in development from the first commit.** It costs nothing and it means the day state and screen disagree, you're already looking at the answer instead of installing the tool.
- **Instrument the submission funnel on day one**, not after the first "checkout is broken" report. Log every terminal outcome with its *reason and field*. This is the one instrument that can't be retroactively pointed at a bug that already happened — the failed submits you didn't log are gone forever.
- **Put a schema test harness in place with your first schema.** A table of `[value, expectValid]` cases means "is the rule correct?" is always a millisecond query, never an archaeology dig — and because the schema is shared across the [trust boundary](./concepts.md), that harness guards the server too.
- **Bake accessibility auditing into CI**, and do one manual screen-reader pass per form before it ships. Automated catches the structural regressions cheaply and continuously; the manual pass catches the focus-and-announcement failures the automation is constitutionally blind to.
- **Verify the persistence round-trip in a test that kills and restores the form**, so autosave's crash-survival is proven mechanically instead of hoped for. The draft path is exactly the code that's never exercised until the crash you built it for — so exercise it on purpose.
- **Add a fake-latency toggle to your dev setup** (or make network throttling a habit) so [async](./lessons/L06-async-dependent-fields.md) races and slow-network draft-flush bugs are reproducible on demand rather than only in the wild where you can't attach a debugger.

Configure the panel before the fire, and debugging becomes reading. Skip it, and every form bug starts with the tax of instrumenting a system that's already on fire.

## See also

- [Debugging at Staff Level](./debug.md) — how to *use* these instruments in an actual investigation
- [The route up (concepts)](./concepts.md) — the 10 rungs these tools serve
- [Accessibility](../accessibility/_index.md) — the deep guide behind the Rung 7 honesty check
- [File uploads and media](../file-uploads-and-media/_index.md) — the sub-transaction behind Rung 9 file fields
- [Optimistic UI and undo](../optimistic-ui-and-undo/_index.md) — the submission-feedback patterns of Rung 9
