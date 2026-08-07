# Forms at Scale — The Most-Built Frontend Artifact, Done Right

The route up, one rung at a time. A form is the frontend artifact everyone builds and almost no one builds *well*: a controlled transaction between a user's evolving intent and a system's constraints. The whole discipline reduces to two promises — **never let bad data through, and never lose the user's work** — and every rung below is a piece of keeping them. Each names a concept cluster, gives you a **Handle** (a one-line mental model to carry), and links to its lesson. Work them in order; each assumes only the rungs beneath it. The throughline: a form is a *transaction*, and a great form is one you can't corrupt and can't lose.

---

## Rung 1 — [Beginner] The Controlled Input

**Cluster: The value binding — a field is a projection of state**

Under every framework, an input on screen shows a value, and the question that defines forms is: *who owns that value?* In a **controlled** input, your state owns it — the input displays `value` from state, each keystroke fires `onChange`, you update state, and the re-render puts the new value back on screen. The DOM node is just a window onto your state. In an **uncontrolled** input, the DOM owns the value and you read it later via a ref. Controlled is the default mental model because it makes the value *derivable, inspectable, and validatable* at any instant — "read the form" becomes "read state," never "scrape the DOM." This one binding is the atom every form on every rung above is assembled from.

**Handle:** Wire an input's `value` to state and `onChange` back into it; if you break the loop, the field goes read-only — the screen is downstream of the truth, never the truth itself.

→ [Lesson 1](./lessons/L01-controlled-inputs.md)

---

## Rung 2 — [Beginner] Field State Beyond the Value

**Cluster: Dirty, touched, focused — the metadata that drives everything**

A field's value is not enough to build a good form. You also need to know: has this field *changed from where it started* (**dirty** vs **pristine**), and has the user *visited and left it* (**touched**/visited), and is it focused right now? Dirty is computed as current-value-versus-**initial**-value, not "did a keystroke ever land here" — type a character and delete it and the field is clean again. This metadata is not bookkeeping for its own sake: dirty is what powers unsaved-changes detection and autosave (Rung 8), and touched is what lets you show an error at the right moment instead of yelling while the user is still typing (Rung 3). Owning initial values also gives you a correct **reset** — snap every field and its metadata back to start.

**Handle:** The value is *what* they typed; dirty and touched are *how far they've come* and *whether they've left* — errors and autosave both key off the journey, not the value.

→ [Lesson 2](./lessons/L02-field-state-dirty-touched.md)

---

## Rung 3 — [Novice] Validation and the Timing of Errors

**Cluster: Validity rules, and — harder — *when* to show them**

Validation has two halves and beginners only see one. The easy half is the rule: this field is required, this must be an email, this must be ≥ 8 characters. The hard half — the one that separates a form that feels helpful from one that feels hostile — is *timing*. Show the "invalid email" error on the first keystroke of `a@` and you've scolded a user mid-thought (the **premature-error** anti-pattern). The mature pattern: don't error while a field is being filled for the first time; validate on **blur** (using touched from Rung 2), and only *after* a field has errored once do you switch it to revalidate on every change so the user sees the error clear in real time. And whatever the interaction pattern, you validate everything again on **submit**, because untouched-but-invalid fields must not slip through. Placement matters too: the message lives adjacent to its field where eye and cursor already are.

**Handle:** Validate late, then eagerly — silent until blur, loud once wrong, and always re-checked on submit; the rule is easy, the *timing* is the craft.

→ [Lesson 3](./lessons/L03-validation-timing-errors.md)

---

## Rung 4 — [Novice] Schema-Driven Validation

**Cluster: One declarative source of truth for what "valid" means**

Once you have more than a handful of fields, validation rules scattered across a dozen `onChange` and `onBlur` handlers become impossible to see whole or keep consistent. The move is to lift the rules into a single declarative **schema** — Zod, Yup, Valibot, or JSON Schema — that describes the data's shape and constraints in one place: the fields, their types, their bounds, their formats, their inter-field rules. The form doesn't hand-run rules anymore; it hands the values to the schema and gets back structured errors, usually through a **resolver** that adapts the schema to your form library. The compounding win: a good schema also *emits the static types*, so "what the data is" and "what makes it valid" stop being two things you sync by hand and become one artifact you derive both from. This schema is also the thing you'll share across the network boundary at Rung 5.

**Handle:** Stop scattering rules across handlers — describe valid *once* as data, and derive validation and types from the same source so they can't drift.

→ [Lesson 4](./lessons/L04-schema-driven-validation.md)

---

## Rung 5 — [Intermediate] The Trust Boundary

**Cluster: Client validation is UX; server validation is truth**

The single most important thing to internalize about form validation: **the client validation is a courtesy and the server validation is the gate.** Anything running in the browser can be bypassed — dev tools, a crafted request, a disabled script — so every rule that actually protects your data has to run on the server too. This is not duplicated effort to be resented; it's **defense in depth**, and the way you keep the two copies from drifting is to *share the schema* (Rung 4) across the wire so both sides validate against the exact same definition. The part most engineers never build well is the return trip: the server finds a problem the client couldn't (this email is already taken, this promo code expired, this SKU is out of stock), responds with a structured per-field error (typically **422 Unprocessable Entity**), and you **map** those errors back onto the right fields so a server-only failure renders inline, next to the offending input, indistinguishable from a client-side error.

**Handle:** The client says "looks fine, go"; the server says "is fine, committed." Share the schema so they agree, and always have a path to paint a server's "no" back onto the field that earned it.

→ [Lesson 5](./lessons/L05-mirrored-client-server-validation.md)

---

## Rung 6 — [Intermediate] Async and Dependent Fields

**Cluster: Validation that calls the server, and fields that watch each other**

Two complications that arrive together in real forms. First, **async validation**: some rules can only be answered by the server *as the user types* — is this username free, is this coupon valid. That drags in a cluster of distributed-systems problems in miniature: **debounce** so you don't fire a request per keystroke, **cancel** stale in-flight requests (AbortController), and guard against **race conditions** so a slow earlier response can't land after and clobber a newer one. Second, **dependent fields**: fields whose validity or existence depends on other fields — **cross-field** rules (confirm-password must equal password, end date after start date), **conditional** fields that appear only when another field takes a certain value ("Other" reveals a text box), and **derived** options (choosing a country repopulates the state dropdown). The discipline for both is to keep the dependency logic in the schema/model where it can be reasoned about, not smeared across view event handlers where it rots.

**Handle:** Async validation is a tiny distributed system — debounce, cancel, ignore stale answers; dependent fields are a tiny spreadsheet — some cells are computed from others. Keep both in the model, not the markup.

→ [Lesson 6](./lessons/L06-async-dependent-fields.md)

---

## Rung 7 — [Advanced] Accessible Errors and Focus

**Cluster: A form everyone can actually operate**

A form is the densest interactive surface most apps have, and it's where accessibility is most often broken and most consequential. The platform gives you a contract; honoring it is the work. Every control gets a real, associated **`<label>`** (not a floating placeholder standing in for one). Each error is tied to its field with **`aria-describedby`** so a screen reader reads the error when the field is focused, and the field is marked **`aria-invalid`** so its state is announced, not just colored red. Errors that appear dynamically must be spoken through a **live region** (`aria-live` / `role="alert"`), because a sighted user sees new red text but a screen-reader user is told nothing unless you announce it. And on a failed submit you **manage focus** deliberately — move it to the first invalid field, or to an **error summary** at the top that lists and links to each failure — instead of leaving someone to tab blindly through forty fields hunting for what went wrong. Groups of related controls get **`<fieldset>`/`<legend>`**. Done right, keyboard and screen-reader users get a form that *works*, and you get sharper thinking about what each control actually *is*.

**Handle:** Red text is not an error message to a screen reader — associate it, mark the field invalid, announce it in a live region, and send focus to the first failure on submit.

→ [Lesson 7](./lessons/L07-accessible-errors-focus.md)

---

## Rung 8 — [Advanced] Never Lose the User's Work

**Cluster: Autosave, drafts, and recovery — the second promise**

Half of the craft is never losing what the user has entered — and long forms get abandoned, reloaded, crashed, and back-buttoned constantly. The mechanism is to wire **dirty** state (Rung 2) into persistence: a **debounced autosave** that writes the in-progress form somewhere durable. Two tiers matter — **local** (localStorage/IndexedDB) for instant, offline-proof durability against a crash or accidental close, and **server** drafts for cross-device continuity. On return you **recover** the draft and offer to restore it. You guard navigation: a `beforeunload` prompt and an in-app **unsaved-changes** guard so a stray click doesn't vaporize twenty minutes of work. And you handle the genuinely hard parts of persistence: *what not to save* (never the password field, never the raw file bytes), how to **reconcile** a local draft against a server copy that changed underneath it, and when a draft is too **stale** to trust. This is the rung that turns "a form" into "a form that never loses your work."

**Handle:** Dirty means unsaved; unsaved means at-risk. Autosave the recoverable parts locally *and* remotely, guard the exits, and know what you must never persist.

→ [Lesson 8](./lessons/L08-never-lose-user-work.md)

---

## Rung 9 — [Expert] Wizards, Files, and the Submission Lifecycle

**Cluster: A long form as a resumable, partially-failable transaction**

At real size a form stops being one page you submit and becomes a *multi-part transaction that can pause and fail partway through* — and three concerns converge. **Multi-step wizards:** a 40-field form split into steps over **one coherent form model** (not disconnected pages that each own a slice of state), with per-step validation gating advancement, **deep-linkable** steps, correct back/forward, and progress that survives a refresh by resuming from persisted state (Rung 8). **File fields:** uploads are their own sub-transaction — you upload *ahead* of submit (often straight to storage via a **presigned URL**), show **progress**, allow cancel and **resume**, and let the final submit carry a *reference* to the uploaded file rather than shipping bytes inside the form post. **The submission lifecycle:** the final commit needs a **submitting** state that disables the button and blocks **double-submit**, an **idempotency key** so a retried or network-doubled request can't create two records, **optimistic** feedback where appropriate, and — the part everyone fakes — *real* recovery when the server rejects the whole thing after the user hit submit: restore the form, surface the reason, don't lose a field.

**Handle:** Completing a big form is a transaction, not a click — steps resume, files upload ahead and reference in, and submit is idempotent, un-double-clickable, and *recoverable* when it fails.

→ [Lesson 9](./lessons/L09-wizards-files-submission.md)

---

## Rung 10 — [Master] Forms at Scale

**Cluster: Performance, architecture, and the whole system judgment**

The capstone is keeping a genuinely large form fast *and* composing everything below into one architecture whose choices reinforce each other. The performance problem is specific and famous: a naive controlled form re-renders *every field on every keystroke*, so at forty-plus fields typing gets laggy. You need to know *why* (each keystroke updates the form state that every field subscribes to) and the levers to fix it — **field-level subscriptions** so only the edited field re-renders, **uncontrolled/ref-based** models that keep values in the DOM until you need them (react-hook-form's core trick), render **isolation**, and **virtualization** for forms with hundreds of rows — plus the tradeoff each makes (uncontrolled buys speed but complicates cross-field reactivity). Above performance sits architecture judgment: choosing roll-your-own vs **react-hook-form** vs **Formik** vs **TanStack Form** vs **Final Form** for a given app and defending it; wiring schema (4), the trust boundary (5), dependency logic (6), accessibility (7), persistence (8), and the submission lifecycle (9) into a system where a schema change flows to types, client rules, and server rules at once. Mastery is holding the whole thing — the 40-field form that never loses work and never leaks bad data — and walking a skeptical team through every tension you resolved.

**Handle:** Big forms lag because everything re-renders on every key — isolate what re-renders, then compose schema, validation, persistence, a11y, and submission into one system you can defend field by field and tradeoff by tradeoff.

→ [Lesson 10](./lessons/L10-forms-at-scale-architecture.md)
