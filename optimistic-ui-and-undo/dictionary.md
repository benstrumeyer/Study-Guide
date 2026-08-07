# Optimistic UI & Undo — Dictionary

**acknowledge vs complete** — Two different points a request can "succeed" at: acknowledged means the server received and queued it (e.g. HTTP 202), complete means it actually finished processing. Optimistic UI usually updates on submission, not on either of these, so it's worth being precise about which one a "success" response actually represents.

**act-now-plus-undo** — The pattern of letting an action run immediately and reversibly, instead of blocking it with a confirmation prompt. The user acts now; if it was a mistake, they undo, rather than being interrogated before they're allowed to act at all.

**authoritative value** — The value the server (or whatever system owns the data) considers correct. When a client's optimistic guess and the authoritative value differ, the authoritative value wins during reconcile.

**background request** — The actual network call that runs behind an optimistic update, invisible to the user unless it fails. The UI has already moved on; this request is just catching up.

**blast radius** — How much damage a destructive action does and how hard it is to contain — one row vs a whole table, one user vs a whole org. Blast radius is the main variable for deciding whether undo is enough or something stronger (confirm dialog, typed confirmation) is warranted.

**collaborative editing** — Multiple users editing the same data concurrently, which is where conflict, optimistic concurrency, and merge strategies stop being edge cases and become the normal path.

**conflict** — A state where the client's assumed version of the data and the server's actual version have diverged — usually because someone else changed it in between. Conflicts must be detected (via version/etag/updated_at) and resolved (last-write-wins, merge, or prompt-the-user).

**confirm dialog** — A modal that blocks the user and asks "Are you sure?" before letting a destructive action proceed. Effective at preventing mistakes but also trains users to click through without reading; this guide's stance is to prefer undo over confirm dialogs for most destructive actions.

**deferred commit** — Delaying the real, hard-to-reverse effect of an action (e.g. actually deleting a row, actually sending an email) until after a grace window has passed, so an undo during that window can cancel it cleanly before anything irreversible happens.

**destructive action** — Any action that discards data or is expensive/impossible to reverse — delete, archive, send, publish, bulk-edit. The category of action this whole guide is about softening the risk of.

**double-submit** — A user triggering the same mutation twice, usually by clicking a button twice (double-click, or click again after a slow response with no visible feedback). A primary source of duplicate mutations that idempotency is meant to neutralize.

**duplicate mutation** — Two (or more) copies of what should have been a single write reaching the server — from a double-submit, a retry, or an offline queue replaying an already-sent request. Idempotency keys and server dedup windows exist to make duplicates harmless.

**durable mutation queue** — An offline queue that survives app restarts and crashes (persisted to disk/local storage), not just held in memory, so queued mutations aren't lost if the app closes before reconnecting.

**etag** — See **version / etag**.

**grace window** — The time period after a destructive action during which it can still be undone before it's actually committed. Also called an undo window.

**hard delete** — Permanently removing data with no path back — the record is actually gone from the store. Contrast with soft delete, which just marks it hidden/deleted while keeping it recoverable.

**idempotency** — The property that performing the same operation multiple times has the same effect as performing it once. The core defense against duplicate mutations caused by retries or double-submits.

**idempotency key** — A unique token the client attaches to a mutation request so the server can recognize "I've already processed this exact request" and return the original result instead of applying it again.

**idempotent operation** — An operation that can safely be repeated without changing the outcome beyond the first application — e.g. "set status to done" (repeating it is a no-op) as opposed to "increment count by 1" (repeating it changes the result each time).

**intermittent connectivity** — A network condition where the client is sometimes online and sometimes not, often flickering between the two — the real-world condition that offline queueing and replay-on-reconnect are built to survive.

**last-write-wins** — A conflict-resolution strategy where, when two writes conflict, the one with the later timestamp (or that arrives last) simply overwrites the other. Simple to implement but silently discards the loser's changes — fine for low-stakes data, risky for anything a user would be upset to lose.

**latency gap** — The window between a user taking an action and the server confirming it succeeded. Optimistic UI exists specifically to hide this gap from the user.

**merge** — A conflict-resolution strategy that combines both conflicting versions of the data (field-by-field, or via a diff/patch algorithm) instead of one side unconditionally overwriting the other. More correct than last-write-wins but harder to implement, especially for freeform text.

**mutation abstraction** — A shared client-side layer (e.g. a hook, a queue manager, a "mutation" object) that handles the optimistic-update/rollback/reconcile/retry machinery once, so individual features don't each reimplement it by hand.

**mutation lifecycle** — The full sequence a write goes through: optimistic update applied locally → request sent → settle (server responds) → reconcile (local state reconciled with server truth, success or rollback). The backbone concept this whole guide organizes around.

**mutation log** — An ordered record of mutations that have been made or queued, used to replay them (e.g. on reconnect) or to audit/debug what happened and in what order.

**natural key** — A value inherent to the data itself (email address, SKU, username) that can identify a record, as opposed to a database-generated ID. Sometimes used for dedup — two mutations with the same natural key are recognized as "the same thing" even without an explicit idempotency key.

**non-idempotent operation** — An operation whose result changes if it's applied more than once — e.g. "append to list," "increment counter," "charge card." These are exactly the operations that need idempotency keys or other dedup protection, since retries or duplicates actually change the outcome.

**normalized field** — A field in local client state that's kept in a canonical, deduplicated shape (e.g. entities stored by ID in a lookup table rather than duplicated inside every list that references them), so that when reconcile updates the authoritative value once, every view referencing it updates consistently.

**offline queue** — A client-side queue that holds mutations made while there's no network connection, so they aren't lost and can be sent once connectivity returns.

**optimistic concurrency** — A strategy for handling concurrent writes that doesn't lock the record up front; instead it lets the write proceed optimistically and checks at write-time (via a version/etag) whether the underlying data has changed since it was read, rejecting or flagging the write if so.

**optimistic UI** — The broader design philosophy of showing the result of an action immediately, before the server has confirmed it, on the assumption it will usually succeed. Optimistic update is the mechanism; optimistic UI is the pattern/philosophy built on it.

**optimistic update** — Updating the local UI state to reflect an action's expected result immediately, before the server has confirmed the action succeeded — with a plan to roll back if it turns out to have failed.

**pending / failed / synced** — The three states a queued or in-flight mutation can be in from the client's point of view: pending (sent or queued, not yet resolved), failed (server rejected it or it errored out), synced (confirmed successful and reconciled with server truth).

**pending state** — The UI state representing "this optimistic update is still unconfirmed" — often shown as a subtle visual cue (dimmed, a small spinner badge) rather than a full blocking spinner, since the content itself is already showing the optimistic result.

**perceived performance** — How fast an app *feels* to use, as distinct from how fast it actually is on the network. Optimistic UI's main payoff is improving perceived performance without necessarily improving actual latency.

**pessimistic update** — The opposite of optimistic update: wait for the server to confirm before changing anything in the UI. Safer in the sense that the UI never shows something that didn't happen, but slower-feeling and the default pairing with spinner-and-wait.

**policy layer** — A layer of the app that decides, per action or action-type, which treatment to apply (optimistic, optimistic+undo, confirm dialog, or queue-when-offline) — centralizing that decision instead of scattering ad hoc choices across every feature.

**prompt-the-user** — A conflict-resolution strategy where, instead of auto-resolving via last-write-wins or merge, the system surfaces the conflict to the user and lets them choose which version to keep or how to combine them.

**reconcile** — The step in the mutation lifecycle where local optimistic state is brought back into agreement with server truth — either by confirming the optimistic guess was correct (often just replacing temp values with authoritative ones) or by rolling back if the request failed.

**reconciliation** — See **reconcile**; used interchangeably as the noun form for the general process of bringing client and server state back into agreement.

**rebasing intent** — In collaborative editing, reapplying a user's still-pending local changes on top of a newer server state after a conflict, rather than discarding them — analogous to a git rebase, preserving what the user meant to do even though the base moved.

**replay on reconnect** — Sending every mutation that was queued while offline, in order, once the client regains connectivity — the mechanism that makes an offline queue actually take effect.

**retry** — Re-attempting a mutation that failed or timed out, typically automatically and with backoff. Retries are exactly why idempotency matters: without it, a retried request risks applying the same effect twice.

**rollback** — Reverting an optimistic update back to its prior state because the server ultimately rejected or failed the underlying request. Requires having kept a state snapshot to revert to.

**server dedup window** — A time window during which the server remembers recently-processed idempotency keys (or equivalent) so it can recognize and ignore a duplicate mutation arriving again, rather than applying it a second time.

**server truth** — Synonym for authoritative value at the level of "the server's version of reality" — what reconcile ultimately defers to when optimistic and actual results disagree.

**settle** — The moment a background request finishes and returns a definite outcome — success or failure — ending the pending state and triggering reconcile.

**silent failure** — A background request that fails without the user ever being told, because the UI already moved on optimistically and nothing surfaced the error. A real risk of optimistic UI if rollback and error surfacing aren't implemented carefully.

**soft delete** — Marking a record as deleted (e.g. a `deleted_at` flag) without actually removing it from storage, so it can be restored — the mechanism that typically backs an undo window or trash/recycle bin for destructive deletes.

**spinner-and-wait** — The pessimistic-update UX pattern: show a loading spinner and block interaction until the server responds. What optimistic UI is designed to replace for actions that usually succeed.

**stale read** — Reading data that was correct at some point but has since been changed by someone/something else, so it no longer matches server truth. The setup condition that leads to a conflict when the client later tries to write based on that stale read.

**state snapshot** — A copy of the local state taken right before an optimistic update is applied, kept around so rollback has something exact to revert to if the request fails.

**sync state** — The overall status of a piece of client data with respect to the server — whether it's fully synced, has pending local changes, or has failed to sync — often summarized per-record as pending/failed/synced.

**temp-ID remapping** — The process of replacing a temporary ID (assigned locally to an optimistically-created record) with the real, server-assigned ID once the request settles — including updating every reference to that ID in local state.

**temporary ID** — A locally-generated placeholder ID (e.g. a UUID or negative number) assigned to a record created optimistically, before the server has assigned its real ID. Exists so the UI has something to key on before the round-trip completes.

**toast-and-undo** — The concrete UI affordance pairing a brief toast notification ("Item deleted") with an inline Undo button, active for the grace window — the most common implementation of act-now-plus-undo.

**treatment (optimistic/undo/confirm/queue)** — The specific handling strategy chosen for a given action type: apply optimistically with no safety net, apply optimistically with an undo window, block with a confirm dialog, or queue for later if offline. Decided by the policy layer, usually based on blast radius and reversibility.

**trust contract** — The implicit promise an optimistic UI makes to the user: what you see immediately reflects what will actually happen, and if it doesn't, you'll be told and the UI will correct itself. Violating this (via silent failure or unreliable rollback) breaks user trust in the whole interaction model, not just that one action.

**typed confirmation** — A stricter variant of the confirm dialog that requires the user to type something (e.g. the resource's name, or the word "delete") before the destructive action proceeds. Reserved for very high blast-radius actions where even undo isn't considered sufficient protection.

**undo window** — See **grace window** — the span of time an action remains reversible via an Undo affordance before it's permanently committed.

**updated_at** — A timestamp field on a record showing when it was last modified, often used (sometimes alongside or instead of a version number) to detect whether a client's copy of a record is stale before allowing a write.

**version / etag** — A value attached to a record that changes every time it's written, used to detect conflicts: the client sends back the version it read, and the server rejects (or flags) the write if the current version doesn't match, meaning the record changed underneath it. `etag` is the HTTP-standard name for this concept.
