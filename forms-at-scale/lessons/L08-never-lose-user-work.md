# Never Lose the User's Work
> Dirty state is the trigger, debounce is the pacing, and draft recovery is the promise you keep after a crash, a closed tab, or a dead battery.

**Tier:** 8/10 - Never Lose the User's Work | **Lesson handle:** `never-lose-user-work`

## Intuition

Picture a 40-field intake form: medical history, employer details, three dependents, a paragraph of free text in the "anything else we should know" box. Fifteen minutes in, the user's laptop sleeps, or the WiFi drops, or a toddler slams the laptop shut. They come back. What do they see?

If the answer is a blank form, you have built a trap, not a form. Every field they touched is gone, and the emotional cost of re-entering it is worse than the time cost — the second pass through "describe your symptoms" feels like being disbelieved the first time.

Autosave and draft recovery exist to make that scenario boring. Not "we tried to save your work" — "your work is saved, provably, and we can prove it back to you when you return." That's the bar. Everything in this lesson is in service of that bar: knowing *when* to save (dirty state, debounced), *where* to save (local first, server for durability), *what never to save* (secrets, files, anything stale-dangerous), and *how to reconcile* when a draft and the live record disagree.

This lesson assumes fields already carry dirty/touched metadata (Lesson 2) and that validation and the schema exist (Lessons 3-5). Autosave doesn't wait for the form to be valid — it saves the mess too, because the mess is what the user will want back.

## What's actually happening

Three separate mechanisms get bundled under "autosave," and conflating them is where most implementations go wrong.

**1. Local persistence** — writing the current form state to `localStorage`, `IndexedDB`, or (rarely, for large blobs) the filesystem, on the user's own device. This is fast, synchronous-ish, free, and survives tab closes and browser crashes. It does *not* survive "user switches devices" or "user clears browser data," and it must never hold anything you wouldn't want sitting in plaintext on a shared computer.

**2. Server-side draft persistence** — periodically POSTing/PATCHing the in-progress form to your backend as a draft record, distinct from the final submission. This survives device loss and lets the user resume on their phone. It costs a network round trip, so it's paced more conservatively than local saves, and it needs its own storage model (a `drafts` table or a `status: draft` flag on the real record) plus a strategy for staleness.

**3. Navigation guards** — intercepting the moment the user is about to *leave* with unsaved changes (closing the tab, clicking a nav link, hitting back) and either saving synchronously or warning them. This is the last line of defense for the gap between "last successful autosave" and "right now."

All three are gated by the same signal: **dirty state**. A pristine form has nothing worth saving — don't write to storage, don't hit the network, don't intercept navigation. This is why Lesson 2's dirty tracking isn't decoration; it's the on/off switch for this entire lesson. "Dirty" here should mean "differs from the last successfully persisted state," not just "differs from initial load" — otherwise every keystroke after the first autosave re-triggers a redundant write even when nothing new happened.

### Why debounce, and why two different rhythms

Naive autosave fires on every `onChange`. For a text field, that's a network call per keystroke — wasteful, racy (see below), and rate-limit-inviting. The standard fix is debouncing: wait for a pause in typing (typically several hundred milliseconds to a couple of seconds, tuned to the field) before persisting, and reset the timer on every new change.

Local and server saves usually run on different clocks. Local storage writes are cheap, so a shorter debounce (some hundreds of ms) is fine and gives the user near-instant "safety." Server draft saves are expensive and rate-limited by nature (your API, your database writes), so a longer debounce (multi-second) plus a periodic ceiling ("save at least every N seconds even if the user never pauses") is the common pattern. Some systems also save on blur — when the user tabs out of a field — as a natural pause point that doesn't need a timer at all.

> **Common misconception:** "Debounce the save function" and "debounce the save *request*" sound the same but aren't. If you debounce only the function call but let each call fire its own independent network request without cancellation, a slow request can land *after* a newer one and overwrite fresh data with stale data. You need to either cancel in-flight requests when a new save supersedes them, or make the server accept only the latest write (see reconciliation below).

### The race condition at the heart of autosave

```mermaid
sequenceDiagram
    participant U as User typing
    participant C as Client (debounced)
    participant S as Server

    U->>C: keystroke → field = "Ben S"
    C->>C: debounce timer starts (2s)
    U->>C: keystroke → field = "Ben St"
    C->>C: timer resets
    Note over C: user pauses
    C->>S: PATCH draft {field: "Ben St"} (req A)
    U->>C: keystroke → field = "Ben Stru"
    C->>C: new debounce timer starts
    C->>S: PATCH draft {field: "Ben Stru"} (req B)
    S-->>C: req B resolves (fast path)
    S-->>C: req A resolves late (slow path) — overwrites "Stru" with "St"!
```
**Out-of-order network responses can silently roll back a newer save with an older one — sequence saves with a version token or request-id, not arrival order.**

The fix is one of: (a) cancel request A when B is issued (AbortController), (b) tag every save with a monotonically increasing version/timestamp and have the server (or client, on response) reject/ignore writes older than the last accepted one, or (c) just don't allow two saves in flight — queue the next save until the current one settles. Option (b) is the most robust because it also protects against retries and slow mobile networks reordering things you didn't even initiate concurrently.

### The autosave lifecycle

```mermaid
stateDiagram-v2
    [*] --> Clean: form loaded (or draft restored)
    Clean --> Dirty: user edits a field
    Dirty --> Saving: debounce timer fires
    Saving --> Clean: save succeeds, state matches persisted
    Saving --> Dirty: user edits again mid-save
    Saving --> SaveFailed: network/server error
    SaveFailed --> Dirty: retry queued, still unsaved
    Dirty --> Saving: navigation guard forces sync save
    Clean --> [*]: successful submission clears draft
```
**"Dirty" isn't a UI label — it's the state machine's gate for every write, retry, and exit-guard decision.**

Note the `Saving --> Dirty` transition: if the user keeps typing while a save is in flight, the form is dirty again the instant that save resolves, because what's on screen no longer matches what was just persisted. This is what makes the debounce-and-supersede logic above non-optional rather than an edge case.

### Local vs. server: what goes where

| Concern | Local (localStorage/IndexedDB) | Server draft |
|---|---|---|
| Survives tab close / crash | Yes | Yes |
| Survives new device / cleared browser data | No | Yes |
| Round-trip cost | ~0 (sync-ish) | Network latency + server write |
| Good debounce interval | short (hundreds of ms) | longer (seconds) + periodic ceiling |
| Holds secrets/PII safely? | No — treat as semi-public | Depends on your backend's normal trust boundary |
| Holds files/uploads? | No (size limits, binary awkward) | Yes, but as their own sub-resource (Lesson 9), not inline in the draft JSON |
| Typical trigger | every debounced change | debounced change + periodic + before navigation |
| Failure mode | quota exceeded, silently disabled in private/incognito | network error, 4xx/5xx, needs retry/backoff |

Most production forms use both, layered: local save is the fast, always-on safety net; server save is what makes the draft available anywhere and is the one that matters for "I lost my laptop." Treat local storage as a cache of the server draft, not a second source of truth — if they disagree, the reconciliation policy below decides who wins.

### What never to persist

Autosave has an obvious dark side: fields you save automatically get saved *whether or not the user meant to commit them*, and they get saved to whatever storage medium you chose — which for `localStorage` is unencrypted, readable by any script on the origin, and often still sitting there long after the session ends.

Never autosave, at least never to client-side storage in raw form:
- Passwords, password confirmations, security-question answers.
- Payment details — card numbers, CVVs. (PCI scope alone should stop you.)
- Government IDs, SSNs, and other fields your compliance regime restricts, unless the storage is already covered by the same compliance controls as your real database.
- File contents (base64-encoding a resume into `localStorage` will also blow your quota).
- Anything the user might reasonably expect to type once and have forgotten, like a one-time invite code.

The pattern is: autosave the *shape* of progress (which step they're on, which optional fields are filled) even when you deliberately skip the sensitive value itself, so draft recovery can say "you're on step 3, please re-enter your card number" instead of pretending step 3 never happened.

### Draft recovery: the return trip

Saving is half the feature. The other half is what happens when the user comes back — same tab tomorrow, different tab today, different device next week. Recovery has to answer three questions before it shows anything:

1. **Does a draft exist for this form/user?** Keyed by form id + user id (or session id for anonymous flows), not just form id — two users on a shared computer must never see each other's drafts.
2. **Is it newer than what's already loaded?** If the page just loaded fresh initial values from the server (e.g., editing an existing record) and a local draft also exists, compare timestamps. A draft older than the current server record's `updatedAt` is stale and should usually be discarded or offered as "restore anyway?" rather than applied silently.
3. **Is it still valid against today's schema?** Forms change. A draft saved against last month's version of the form may reference a field that no longer exists, or be missing a field that's now required. Validate the draft through the current schema on load; drop or flag fields that don't fit rather than crashing the restore.

```mermaid
flowchart TD
    A[Form mounts] --> B{Local draft exists?}
    B -- No --> Z[Load normally, clean state]
    B -- Yes --> C{Server draft also exists?}
    C -- No --> D{Local draft newer than<br/>server record's updatedAt?}
    C -- Yes --> E{Local vs server draft:<br/>compare version/timestamp}
    D -- Yes --> F[Offer restore from local]
    D -- No / stale --> Z
    E -- Local newer --> F
    E -- Server newer --> G[Offer restore from server,<br/>discard stale local copy]
    F --> H{Draft passes current schema?}
    G --> H
    H -- Yes --> I[Populate form, mark dirty,<br/>resume autosave]
    H -- No --> J[Strip invalid fields,<br/>surface what was dropped]
    J --> I
```
**Never silently apply an old draft over fresher server data — always compare timestamps/versions and let staleness lose.**

For the actual UI moment, two patterns dominate: silently restore and show a dismissible "we restored your progress from earlier today" toast, or ask explicitly ("Continue where you left off?" / "Start fresh"). Silent restore is friendlier for short forms and single-device use; an explicit prompt is safer once server drafts mean the "old" data could be surprising (e.g., they finished this form on their phone already and the laptop draft is now stale).

### Reconciling stale drafts

The hard case: local draft, server draft, and the live record can all disagree, and you need one rule, applied consistently, not three special cases:

- **Last-write-wins by timestamp** is the simplest and correct default for single-user forms — compare `updatedAt` on each candidate and take the newest. This requires every save (local and server) to carry a real timestamp set at save time, not at read time.
- **Server draft is authoritative once it exists** is a stricter variant: once a server draft has been created, local storage is demoted to a cache that gets overwritten on every successful sync, and conflicts are resolved server-side. This avoids split-brain when the user has multiple tabs or devices open, at the cost of one more round trip before you can trust local state.
- **Field-level merge** (keep whichever value is newer, per field, not per whole draft) is occasionally worth it for very long forms edited across sessions, but it's real complexity — most forms don't need it, and guessing wrong here (silently merging conflicting edits) is worse than asking the user to pick.

Don't build field-level merge speculatively. Start with last-write-wins at the whole-draft level; only go finer-grained if you have actual evidence of users editing the same form from two places concurrently.

## The workflow (copy this)

1. **Confirm dirty state is real, not a proxy.** Reuse Lesson 2's dirty tracking; add a distinct "synced" flag per field-set (or per whole form for simple cases) that flips false on any change and true only when a save round-trip for *that* state has confirmed.
2. **Wire the debounced local save first.** On any dirty change, debounce (short interval) and write the full form state (minus excluded fields) to `localStorage`/`IndexedDB` with a `savedAt` timestamp and a form/schema version.
3. **Layer the debounced server save.** Longer debounce, plus a periodic ceiling timer so long uninterrupted typing sessions still checkpoint. Save via PATCH to a draft resource, not the final submission endpoint. Cancel or version-guard in-flight requests (AbortController + version token) so slow responses can't clobber newer ones.
4. **Add the navigation guard.** On `beforeunload` (tab close) warn if dirty and not yet synced; on in-app route changes, either force a synchronous save-and-wait or block with a confirm dialog. Keep this guard's dirty check tied to "unsynced," not "ever dirty" — a saved-then-clean form shouldn't warn.
5. **Build the recovery check on mount.** Look for a local draft and a server draft; compare timestamps/versions against each other and against the freshly loaded record; decide restore vs. discard per the reconciliation rule you picked; validate the winning draft against the current schema before applying it.
6. **Surface the recovery decision to the user.** Silent restore + dismissible toast, or explicit prompt — pick one, and always tell them *when* the draft is from ("saved 2 minutes ago" beats silence).
7. **Clear the draft on successful submission.** Both local and server copies. A draft that outlives its submission is the classic bug that shows old data on the *next* new form.
8. **Exclude the never-persist fields explicitly**, at the point where you serialize for save — an allowlist of persistable fields is safer than a denylist of excluded ones, because new sensitive fields added later default to safe.

## Produce the artifact

Sketch (pseudocode, framework-agnostic) the autosave + recovery wiring for a mid-size form. This assumes a `useFormState` hook already tracking `values`, `dirtyFields`, and a Zod-style `schema` (Lessons 2 and 4).

```ts
type Draft = {
  values: Record<string, unknown>;
  savedAt: string;       // ISO timestamp, set at save time
  schemaVersion: string; // bump when the form's shape changes
};

const PERSIST_ALLOWLIST = [
  "employer", "dependents", "notes", "step",
  // deliberately excludes: "ssn", "cardNumber"
];

function serializeForSave(values: Record<string, unknown>): Record<string, unknown> {
  return Object.fromEntries(
    Object.entries(values).filter(([key]) => PERSIST_ALLOWLIST.includes(key))
  );
}

// --- local save: short debounce ---
const debouncedLocalSave = debounce((values) => {
  const draft: Draft = {
    values: serializeForSave(values),
    savedAt: new Date().toISOString(),
    schemaVersion: CURRENT_SCHEMA_VERSION,
  };
  localStorage.setItem(draftKey(formId, userId), JSON.stringify(draft));
}, 400);

// --- server save: longer debounce + version guard ---
let inFlightController: AbortController | null = null;
let lastSentVersion = 0;

const debouncedServerSave = debounce(async (values) => {
  inFlightController?.abort();
  inFlightController = new AbortController();
  const version = ++lastSentVersion;

  try {
    await api.patch(`/drafts/${formId}`, {
      values: serializeForSave(values),
      version,
    }, { signal: inFlightController.signal });
  } catch (err) {
    if (err.name !== "AbortError") queueRetry(values, version);
  }
}, 2500);

// periodic ceiling: force a save every 15s of continuous dirty edits
const ceilingTimer = setInterval(() => {
  if (isDirty && !isSynced) debouncedServerSave.flush();
}, 15000);

// navigation guard
window.addEventListener("beforeunload", (e) => {
  if (isDirty && !isSynced) {
    e.preventDefault();
    e.returnValue = "";
  }
});

// --- recovery on mount ---
async function recoverDraft(formId, userId, serverRecordUpdatedAt) {
  const localRaw = localStorage.getItem(draftKey(formId, userId));
  const local: Draft | null = localRaw ? JSON.parse(localRaw) : null;
  const serverDraft = await api.get(`/drafts/${formId}`).catch(() => null);

  const candidates = [local, serverDraft].filter(Boolean) as Draft[];
  if (candidates.length === 0) return null;

  const newest = candidates.sort((a, b) => b.savedAt.localeCompare(a.savedAt))[0];

  if (serverRecordUpdatedAt && newest.savedAt < serverRecordUpdatedAt) {
    return null; // stale relative to the live record — discard
  }
  if (newest.schemaVersion !== CURRENT_SCHEMA_VERSION) {
    return migrateOrStrip(newest, schema); // drop fields that no longer validate
  }
  return newest;
}
```

The shape to notice: allowlist-based serialization (step 8), a version token guarding the server save (the race fix), a periodic ceiling independent of the debounce, and a recovery function that never applies a draft without checking it against both the live record's timestamp and the current schema.

## Pitfalls

- **Debouncing the call but not the request.** As covered above — two in-flight saves can resolve out of order and roll back progress. Always cancel or version-guard.
- **Autosaving secrets to localStorage.** A password field with two-way binding wired into a generic "save all form state" helper is the easiest way to leak a plaintext password into browser storage that outlives the session.
- **Treating `beforeunload` as reliable.** Browsers limit what you can do in that handler (no async work, no guaranteed synchronous XHR success), and mobile browsers often skip it entirely on backgrounding. Use it as a last-ditch warning, not your actual save mechanism — the debounced saves need to already be doing the real work.
- **No periodic ceiling.** A user who types continuously for two minutes without pausing long enough to trigger the debounce can lose the whole two minutes if something crashes, because the debounce timer never fired. The ceiling timer exists specifically for this.
- **Restoring a draft silently over data the user already submitted elsewhere.** If they finished the form on their phone and open the laptop tab with an old local draft, silent restore looks like the app forgot they were done. Always check against the live record's timestamp, not just against other drafts.
- **Never clearing the draft after submission.** The next time they start a *new* instance of the same form type, they see the old data leak back in. Clear both local and server draft copies on confirmed submit — and be careful that "confirmed" means the server accepted it, not just that the client fired the request (see Lesson 9 on idempotent submission).
- **Schema drift breaking old drafts.** A form field gets renamed or a new required field is added; drafts saved before the change either silently populate a dead key or fail validation entirely. Version your schema and write a migration/strip step, however minimal, rather than assuming drafts and current schema always agree.
- **Saving `File`/`Blob` objects inline in autosave.** They don't serialize to JSON, they blow `localStorage` quotas, and they're not resumable across a page reload anyway. File fields need their own persistence story (Lesson 9) — autosave the *fact* that a file was attached (name, size, an uploaded-asset id) not the bytes.
- **No user-visible confirmation.** If autosave is completely invisible, users don't trust it, and you get support tickets and duplicate re-entry anyway from anxiety alone. A small "saved" indicator (with a timestamp) does more for perceived reliability than a flawless implementation nobody can see.

## Terms used

- **Dirty state** — form or field value differs from the last successfully persisted state (not just from initial load); the gate for triggering any save.
- **Debounce** — delay an action until a pause in triggering events, resetting the delay on each new event; contrast with throttle (fires at a fixed rate regardless of pauses).
- **Draft** — a persisted, non-final snapshot of form state, distinct from the submitted record, identified by form + user (or session).
- **Draft recovery** — the process of detecting, validating, and offering to restore a draft when a form is (re)opened.
- **Navigation guard** — an interception of tab-close or route-change events to save or warn before unsynced work is lost.
- **Race condition (in saves)** — two save requests resolving out of order such that a newer edit is overwritten by an older one that was in flight longer.
- **Version token / version guard** — a monotonically increasing counter attached to each save so stale responses can be identified and ignored.
- **Last-write-wins** — a conflict resolution policy that keeps whichever candidate (local draft, server draft, live record) has the newest timestamp.
- **Schema version** — a tag on the form's shape so old drafts can be checked for compatibility before being applied.
- **Allowlist serialization** — persisting only an explicitly named safe subset of fields, so new sensitive fields default to excluded rather than default to saved.

## Going deeper

- Read your storage layer's actual quota and eviction behavior before relying on it — `localStorage` quotas and private-browsing behavior vary by browser, and silent write failures (quota exceeded) need a caught, handled path, not an uncaught exception that breaks the rest of the form.
- If you're using a framework's built-in persistence helpers (form libraries, or state managers with persistence middleware), check specifically what they debounce, whether they support field exclusion, and whether they hand you a version/timestamp — many general-purpose persistence middlewares are built for app state, not form-specific dirty/exclude semantics, and don't map cleanly onto this lesson's model without configuration.
- `AbortController` is the standard mechanism for cancelling in-flight `fetch` requests in browsers; if your HTTP client wraps `fetch`, confirm it exposes cancellation rather than assuming — some don't by default.
- For the server side of draft storage, decide early whether drafts live in the same table as final records (with a status flag) or a separate table — this affects how you query "does a draft exist," how you garbage-collect abandoned drafts, and how cleanly you can enforce "one draft per user per form."

## Check yourself

<details>
<summary>Questions</summary>

1. Why must "dirty" for autosave purposes mean "differs from last persisted state" rather than "differs from initial load"?
2. Walk through how two debounced server-save requests can resolve out of order, and name two different fixes for it.
3. A user opens a form on a new device and a stale local draft exists on their old device from last week. What should prevent the stale draft from silently overwriting fresher data, and where does that check need to happen?
4. Name three categories of field that should never be autosaved to `localStorage`, and explain the safer alternative for at least one of them.
5. Why is `beforeunload` insufficient as your primary save mechanism, even though it's necessary as a guard?

</summary>
<details>
<summary>Answers</summary>

1. If "dirty" meant only "differs from initial load," the form would look dirty forever after the very first successful autosave, causing every subsequent keystroke to redundantly re-trigger saves and navigation warnings even when the current state is already safely persisted. Tracking against "last persisted state" lets the flag correctly return to clean after each successful save.
2. Request A (save 1) can be delayed on the network while request B (save 2, triggered by later keystrokes) completes first; if A then lands after B, its older payload overwrites B's newer one. Fixes: cancel superseded in-flight requests with `AbortController`, or attach an incrementing version token to each save and have the receiving side reject/ignore any save older than the last accepted version.
3. A timestamp/version comparison against the live server record's `updatedAt` (or against a fresher server-side draft) must happen during the recovery check on mount, before any draft is applied to the form — a draft older than the live record should be discarded or offered as "restore anyway?" rather than applied silently.
4. Passwords/security answers, payment details (card numbers/CVVs), and file contents (or government IDs, per compliance) should never be autosaved raw. For files specifically, the safer alternative is persisting only the fact of attachment (filename, size, an already-uploaded asset id) while the file itself is handled through its own upload sub-transaction.
5. `beforeunload` handlers can't reliably perform async work, aren't guaranteed to run on every exit path (especially on mobile backgrounding), and offer no chance to actually complete a network save mid-navigation — they can only warn. The real persistence has to already have happened via the debounced local/server saves; the guard is a last-resort net for the small gap since the last save, not the save mechanism itself.

</details>
</details>

## TL;DR

- Gate every save (local, server, navigation warning) on **dirty-since-last-persisted**, not dirty-since-load.
- Local save = fast safety net (short debounce, survives crashes, not other devices). Server draft = durable and cross-device (longer debounce + periodic ceiling).
- Debouncing the *call* isn't enough — cancel or version-guard in-flight saves so a slow response can't overwrite a newer one.
- `beforeunload`/route guards are a last-resort warning, not the save mechanism; the real saves must already have happened via debounce.
- Recovery on mount must compare local draft, server draft, and the live record's timestamp — never silently apply an old draft over fresher data.
- Validate a restored draft against the *current* schema; strip or migrate fields that no longer fit rather than crashing the restore.
- Never autosave passwords, payment details, government IDs, or raw file bytes — use an allowlist of persistable fields, not a denylist.
- Clear both local and server draft copies on confirmed submission, or the next new form will show old data.
- Default to last-write-wins for conflict resolution; only build field-level merge if you have real evidence users edit the same form from two places concurrently.
- A visible "saved just now" indicator does more for user trust than an invisible-but-correct implementation.
