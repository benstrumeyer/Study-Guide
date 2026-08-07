# The Content Lifecycle

> Content as a state machine: drafts, versions, approval workflow, scheduling, expiry — and preview as a security boundary rather than a feature.

**Tier:** Novice
**Lesson handle:** content-management-systems/L04-the-content-lifecycle

## Intuition

Think about a document that's actually alive — a legal contract in negotiation, not a note on your desk. It doesn't just have "the current text." It has a version that redline #3 produced, a version that's out for signature, and a version everyone agreed was final six months ago that's still sitting in a filing cabinet because someone might need to reference what was promised back then. At any moment, several versions of the same contract exist simultaneously, and only one of them is the one currently binding. Signing a new version doesn't erase the old ones — it just changes which one counts.

That's what a piece of content in a CMS actually is. Not a row in a table that you overwrite when you edit it. A stack of versions, each one a complete snapshot, with a pointer that says "this one is the live one." Editing content doesn't mutate the live version — it creates a new draft next to it. Publishing doesn't create anything new — it moves the pointer.

Most people's mental model of a CMS starts wrong because word processors trained us wrong. In a word processor, there is one document, and you edit it in place, and undo is the only safety net. A CMS is closer to a version control system with a very opinionated deployment pipeline bolted onto it: content moves through states, some transitions require permission, and "what the public sees" is a deliberate, revocable decision — not just whatever the file currently contains.

## What's actually happening

### Content as a state machine, not a row

The states a piece of content moves through, roughly universal across CMSs even when the exact labels differ:

- **Draft** — being written or edited. Not visible to anyone but the editor (and collaborators, if the system supports shared drafts).
- **In review** — submitted for someone else's sign-off. The author has said "I think this is done."
- **Approved** — a reviewer has said yes. Not live yet — just cleared to go live.
- **Scheduled** — approved, with a future publish time attached. Nothing has changed on the delivery side yet; a job somewhere is waiting for the clock.
- **Published** — this version is now the one the public delivery path serves.
- **Superseded** — a newer version has been published. The superseded version isn't deleted; it's history. You can look at it, diff against it, or roll back to it.
- **Expired** — this piece of content had a scheduled unpublish time, and that time has passed. The content stops being served, automatically, without an editor doing anything at that exact moment.
- **Unpublished** — an editor manually pulled it. Distinct from expired: this was a decision made now, not a decision made in advance.

The critical thing to internalize: **multiple versions coexist.** At any given moment there might be a published version being served, a newer version sitting in review, and a draft after that already being drafted by someone who didn't want to wait. None of these overwrite each other. "Publish" is not "save" — it is the specific act of promoting one particular version to be the one the delivery path reads. Everything else stays right where it was, available for comparison, rollback, or audit.

And the loop matters as much as the states. Editing a published item doesn't touch the published version — it forks a new draft off it. That draft goes through the same states again: review, approval, maybe scheduling, then publish, at which point it becomes the new published version and the old published version becomes superseded. The cycle repeats indefinitely. A content item's full history is the trail of drafts that got promoted, in order, forever.

```mermaid
stateDiagram-v2
    [*] --> Draft: create
    Draft --> InReview: submit
    InReview --> Draft: send back
    InReview --> Approved: approve
    Approved --> Scheduled: set publish time
    Approved --> Published: publish now
    Scheduled --> Published: scheduled time arrives
    Published --> Superseded: newer version published
    Published --> Unpublished: editor pulls it
    Published --> Expired: scheduled unpublish time arrives
    Superseded --> [*]
    Unpublished --> Draft: edit to republish
    Expired --> Draft: edit to republish
    Published --> Draft: edit creates new draft<br/>(published version untouched)
```

Notice the last transition: editing published content doesn't leave the `Published` state — it spawns a sibling draft. The diagram draws it as a transition for readability, but the honest mental model is a fork: the published version keeps serving traffic the entire time its child draft works its way back through review and approval.

### Preview as a security boundary

Here's where content lifecycle stops being an abstract diagram and starts being an actual engineering problem with actual attackers in the threat model.

An editor working on a draft needs to see it rendered — not as raw fields in a form, but as the actual page, with the actual layout, the actual images, the actual related-content widgets, exactly as it will look once published. That's preview. It sounds like a UX nicety. It is not. It is a security boundary, because it requires deliberately building a path that lets an authenticated, authorized user fetch and render **unpublished** content, at the same time as you are building the guarantee that the *public* delivery path can never, under any circumstance, reach that same unpublished content.

Two paths, same content store, radically different trust requirements:

```mermaid
sequenceDiagram
    participant Editor
    participant AuthN as Auth/Session Check
    participant CMS as Content Store<br/>(all versions)
    participant Renderer
    participant Public as Anonymous Visitor
    participant Delivery as Public Delivery API

    Editor->>AuthN: Request preview of draft v7
    AuthN->>AuthN: Verify session, role, edit permission
    AuthN->>CMS: Fetch draft v7 (unpublished)
    CMS-->>AuthN: Draft content
    AuthN->>Renderer: Render with preview flag set
    Renderer-->>Editor: Rendered page, byte-identical to production template

    Note over Public,Delivery: Separate path, no auth token, no draft access
    Public->>Delivery: Request same URL
    Delivery->>CMS: Fetch published version only
    CMS-->>Delivery: Published v6 (or 404 if never published)
    Delivery-->>Public: Rendered page

    Note over CMS: Same store, two query filters:<br/>"give me the newest version"<br/>vs "give me the published version"
