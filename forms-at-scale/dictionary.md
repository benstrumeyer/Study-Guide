# Forms at Scale — Dictionary

## A

**AbortController** — A browser API for cancelling an in-flight `fetch` request. In forms it's used to kill a stale async validation or autosave request when the user keeps typing, so an old response can't overwrite a newer one.

**aria-describedby** — An HTML attribute that points a form field at the element (usually an error or hint) that describes it, so screen readers announce that text when the field receives focus.

**aria-invalid** — An HTML attribute (`aria-invalid="true"`) that tells assistive technology a field currently fails validation, independent of any visual styling.

**aria-live** — An HTML attribute marking a region whose content changes should be announced by screen readers without the user needing to refocus it. Used for error summaries and status messages that appear after the initial page load.

**async validation** — Validation that requires a network round-trip to check (e.g., "is this username taken?", "is this coupon code valid?"), as opposed to validation that can run instantly against static rules.

**autocomplete attribute** — The HTML `autocomplete` attribute (e.g., `autocomplete="email"`) that tells the browser what kind of data a field expects, enabling browser autofill and improving accessibility for users with cognitive or motor impairments.

**autosave** — Automatically persisting form data (locally or to the server) at intervals or on change, without an explicit user "save" action, so work isn't lost.

## B

**beforeunload** — A browser event fired just before a page is closed or navigated away from. Forms use it to show a native "leave site?" confirmation when there are unsaved changes.

## C

**client-side validation** — Validation that runs in the browser before (or instead of) hitting the server. Fast and gives immediate feedback, but never trustworthy on its own since it can be bypassed.

**coercion** — Converting a raw input value (usually a string from an `<input>`) into the type the application actually wants — e.g., turning `"42"` into the number `42`, or `"on"` into `true`.

**conditional field** — A field that is shown, hidden, required, or disabled based on the value of another field (e.g., "Company name" only appears if "Employer" is selected as employment type).

**controlled component** — A form input whose displayed value is driven entirely by application state (e.g., React state) and updated via an `onChange` handler — the framework, not the DOM, is the source of truth for the value.

**cross-field validation** — A validation rule that depends on more than one field at once, such as "confirm password must match password" or "end date must be after start date."

## D

**debounce** — Delaying execution of a function until a burst of triggering events has stopped for a set pause (e.g., "run validation 300ms after the user stops typing"), so it doesn't fire on every keystroke.

**deep link** — A URL that lands a user directly on a specific step or state of a multi-step flow (e.g., `/signup?step=3`) rather than always starting at the beginning.

**defaultValue** — The React prop used to set an uncontrolled input's starting value without taking over subsequent updates — the DOM manages the value from then on.

**defense in depth** — The security principle of layering multiple independent safeguards (client validation, server validation, database constraints) so that a failure or bypass of one layer doesn't compromise the whole system.

**derived field** — A field whose value is computed from other fields rather than typed directly by the user (e.g., "total" computed from "price" and "quantity"), typically read-only or auto-populated.

**dirty** — A field or form state indicating the value has been changed from its initial value at least once. A field can be dirty even if the user changed it and then changed it back, depending on implementation.

**double submit** — The bug where a form is submitted twice (usually from a user clicking submit multiple times before feedback appears), potentially creating duplicate records; prevented by disabling the submit control or using an idempotency key.

**draft recovery** — Restoring a form's in-progress values after an interruption (tab close, crash, navigation away) by reading back a previously autosaved draft.

## E

**error placement** — The design decision of where an error message physically appears relative to its field — typically directly below or beside the field it belongs to, so the association is visually unambiguous.

**error summary** — A single consolidated list of all current validation errors, usually shown near the top of a form, often used alongside inline errors so users (and screen readers) get an overview plus per-field detail.

## F

**field array** — A form field structure representing a variable-length list of repeated sub-fields (e.g., "add another phone number"), supporting add/remove/reorder of entries.

**field state** — The complete set of metadata tracked for a single form field beyond its value — typically includes dirty, touched, visited, error, and validating flags.

**field subscription** — A pattern where a component subscribes only to the state of the specific field(s) it renders, rather than the whole form's state, so it re-renders only when its own data changes.

**field-level error** — A validation error attached to one specific field, as opposed to an error about the form as a whole.

**fieldset** — The HTML `<fieldset>` element used to group related form controls together, typically paired with a `<legend>` to label the group; used both semantically and for accessibility.

**focus management** — Deliberately moving keyboard focus in response to form events (e.g., moving focus to the first invalid field on submit, or to an error summary) so keyboard and screen-reader users aren't left disoriented.

**form-level error** — A validation or submission error that applies to the form as a whole rather than any single field (e.g., "Something went wrong, please try again").

**Final Form** — A form state management library (with a React binding, `react-final-form`) built around a subscription-based state engine, popular before hooks-based alternatives became dominant.

**Formik** — A widely-used React form library that manages values, validation, and submission state via a component/hook API, predating and now largely superseded in new projects by `react-hook-form`.

## I

**idempotency key** — A unique token sent with a submission so that if the same request is retried or received twice (e.g., due to a network retry or double click), the server processes it only once.

**IndexedDB** — A browser database for storing structured data client-side, with much larger capacity than localStorage; commonly used for autosave/draft storage of large or complex form data, including file blobs.

**inline error** — A validation error message rendered directly next to or below the specific field it concerns, as opposed to being collected elsewhere.

**initial values** — The starting values a form is populated with when it first renders — used as the baseline against which dirty/pristine state is measured.

**JSON Schema** — A vendor-neutral, JSON-based standard for describing the shape and constraints of JSON data (types, required fields, formats, etc.), usable for both documentation and runtime validation.

## L

**label association** — Programmatically linking a form field to its visible label (via `<label for>`/`id`, or by wrapping the input in the label) so assistive technology announces the label when the field is focused.

**live region** — The general accessibility concept behind `aria-live`: a page region that assistive technology monitors and announces changes to automatically, without requiring the user to navigate to it.

**localStorage** — A simple browser key-value storage API, synchronous and limited in size (~5-10MB), commonly used for lightweight autosave of form drafts.

## M

**multi-step wizard** — A form broken into a sequence of discrete steps/screens, each collecting a subset of fields, typically with the ability to move forward and back and see overall progress.

**multipart/form-data** — The HTTP content type used to submit forms that include binary data (like file uploads) alongside regular fields, encoding each part separately rather than as a single URL-encoded string.

## N

**navigation guard** — A mechanism that intercepts an in-app route change (as opposed to a full page unload) and prompts or blocks the user when there are unsaved changes.

**normalization** — Transforming a valid input into a consistent canonical form before storage or comparison — e.g., trimming whitespace, lowercasing an email, or standardizing a phone number format.

## O

**onBlur** — The DOM event fired when a field loses focus. Commonly used as the trigger point for marking a field "touched" and running validation, since it fires only once the user has finished interacting with that field for the moment.

**onChange** — The DOM/React event fired whenever a field's value changes. In a controlled component, this is where the new value is captured and written back into application state.

**optimistic update** — Updating the UI to reflect a successful outcome immediately after submission, before the server has actually confirmed it, then reconciling (or rolling back) once the real response arrives.

## P

**per-step validation** — Validating only the fields belonging to the current step of a multi-step wizard before allowing the user to advance, rather than validating the entire form at once.

**premature error** — A validation error shown to the user before they've had a reasonable chance to finish entering a value (e.g., "required" appearing while the field is still empty and untouched on initial render) — a common UX mistake.

**presigned URL** — A time-limited, pre-authorized URL issued by a server (typically for cloud storage like S3) that lets the browser upload a file directly to storage without routing the file bytes through the application server.

**pristine** — The opposite of dirty: a field or form whose value(s) still match their initial values, meaning the user hasn't made an effective change.

## R

**race condition** — A bug where the outcome depends on the relative timing of two async operations — in forms, classically when a fast response to an old request arrives after a slow response to a newer one, and the old data wins.

**react-hook-form** — A popular React form library built around uncontrolled inputs and refs by default (for performance), with hooks-based APIs for validation, error state, and schema resolver integration.

**re-render isolation** — Structuring form state so that a change to one field's value or error only causes that field's component to re-render, not the entire form tree — critical for performance on large forms.

**request cancellation** — Aborting an in-flight HTTP request that is no longer needed (e.g., because the user changed the input again), typically via `AbortController`, to avoid wasted work and stale responses.

**resolver** — An adapter function that plugs a schema library (like Zod or Yup) into a form library's validation pipeline, translating the schema's validation result into the shape the form library expects.

**resumable upload** — A file upload implementation that can survive an interruption (network drop, page reload) and continue from where it left off rather than restarting from byte zero.

**reset** — The action of returning a form's fields (and typically its dirty/touched/error state) back to their initial values, discarding any user changes.

**ref** — A React (or general DOM) handle that gives direct access to a DOM node without going through state/props — used by uncontrolled components to read a field's current value only when needed (e.g., on submit).

**role=alert** — An ARIA role that marks an element as an assertive live region — its content is announced immediately by screen readers as soon as it appears, commonly used for form-level error messages.

## S

**schema** — A declarative description of the shape, types, and constraints a piece of data must satisfy — the basis for schema-driven validation, where validation rules live in one definition rather than scattered imperative checks.

**server error mapping** — The process of translating error information returned by the server (e.g., a 422 response body) back onto the correct fields in the client-side form state, so server-detected errors display like client-detected ones.

**server-side validation** — Validation performed on the server before accepting and persisting data. Mandatory regardless of client-side validation, because the client can't be trusted.

**single source of truth** — The principle that a given piece of data (like a validation rule, or a field's current value) should be defined and read from exactly one place, so client and server (or UI and state) can't silently disagree.

**stale response** — A response to an earlier request that arrives after a more recent request has already been made, and which must be discarded (not applied) to avoid overwriting newer state — the failure mode a race condition produces.

**stepper** — The UI element (often a row of numbered or labeled dots/bars) that shows a user's current position within a multi-step wizard and, usually, which steps are complete.

**submitting state** — A boolean/flag tracked while a form submission is in flight, used to disable the submit button, show a loading indicator, and prevent double submit.

## T

**TanStack Form** — A framework-agnostic form state management library (part of the TanStack ecosystem alongside TanStack Query/Table) designed around fine-grained reactivity and type-safe field APIs.

**throttle** — Limiting a function to run at most once per fixed time interval, regardless of how many times it's triggered — used, e.g., to cap how often an expensive autosave runs during continuous typing.

**touched** — A field state flag indicating the user has interacted with (usually focused and then blurred) the field at least once, regardless of whether its value changed. Used to gate when errors are allowed to show.

**trust boundary** — The conceptual line between data the system controls and data an outside actor (the client, the network) controls; anything crossing it — like form submissions — must be re-validated on the trusted side.

**type inference** — A schema library feature where the TypeScript type of validated data is derived automatically from the schema definition, so the type and the runtime validation can't drift apart.

## U

**422 Unprocessable Entity** — An HTTP status code conventionally used to indicate the request was well-formed but failed validation — the server understood it but rejected the data itself, as distinct from a 400 (malformed request).

**uncontrolled component** — A form input whose value lives in the DOM itself rather than in application state; the value is read out on demand (e.g., via a ref or on submit) instead of being pushed in on every keystroke.

**unsaved changes** — The state where a form's current values differ from what's been saved/submitted, typically the condition that triggers a navigation guard or beforeunload warning.

**upload progress** — Real-time feedback (usually a percentage or progress bar) on how much of a file has been transferred during an upload, derived from progress events on the upload request.

## V

**Valibot** — A TypeScript-first schema validation library similar in purpose to Zod, designed for a smaller bundle size via modular, tree-shakeable function composition.

**validate on blur** — A validation strategy that runs a field's validation when it loses focus, striking a middle ground between validating on every keystroke and only validating at submit.

**validate on change** — A validation strategy that runs validation on every keystroke/value change, giving the fastest feedback but risking premature errors if not combined with a dirty/touched gate.

**validate on submit** — A validation strategy that runs all validation only when the form is submitted, giving no feedback during entry but avoiding any premature-error problem.

**value binding** — The general mechanism connecting a form field's displayed value to a piece of state, whether that's a controlled component's state-to-DOM binding or an uncontrolled component's ref-based read.

**virtualization** — Rendering only the form fields (or rows) currently visible in the viewport rather than the entire large form/list at once, to keep performance acceptable when there are hundreds of fields or entries.

**visited** — A field state flag, similar to touched, indicating the field has received focus at least once; some libraries distinguish "visited" (been focused) from "touched" (been focused and blurred) — check the specific library's definitions since usage varies.

## Y

**Yup** — A JavaScript schema validation library with a chainable, object-shape-based API, historically the most common pairing with Formik.

## Z

**Zod** — A TypeScript-first schema validation library that defines runtime validation and static TypeScript types from the same schema definition, widely used as the resolver source for modern React form libraries.
