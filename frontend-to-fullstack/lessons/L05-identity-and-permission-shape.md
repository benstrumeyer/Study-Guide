# Identity Is a Model: Users, Membership, and Where Permission Lives

> A role column on the user is the single most common modeling mistake in B2B products; here is what to build instead.

**Tier:** Intermediate
**Lesson handle:** Permission is not a property of a user. It is a property of a *relationship* between a user and a resource — model the relationship, not the user.

## The system you're designing

The PM writes this in a ticket:

> "People should be able to share documents with their team. Some people can edit, some should just be able to read. Owners obviously have full control."

That's it. That's the whole spec. It reads like a UI feature — add a share dialog, add an Edit button, add a lock icon for read-only docs. It is not a UI feature. It is a data modeling problem wearing a UI costume, and if you model it wrong, you will spend the next year bolting exceptions onto a `users.role` column until nobody can tell you who can do what to which document without reading the whole codebase.

This lesson designs a document workspace: people, documents, and a sharing relationship between them that has to answer one question correctly, every time, under a hostile client: **can *this* person do *this* thing to *this* document, right now?**

## Intuition

Think about who can edit a shared spreadsheet. It isn't "Dana is an editor" as a fact about Dana — Dana is an editor of the Q3 budget sheet and a viewer of the hiring plan and has never seen the exec comp doc at all. Permission is not paint on the user. It's a fact about a *pair* — (Dana, this document) — and that pair can have a different answer for every document she touches.

The frontend engineer's instinct is to reach for the object model you already know from the client: a `User` object with a `role` field, same as you'd put an `isAdmin` boolean on a class in C#. That works fine when "role" really is global — a superadmin who can touch everything, a support rep who can see everything. It breaks the instant permission becomes *contextual to a resource*, which in any real sharing product is almost immediately. The fix isn't a smarter field on the user. It's recognizing that "Dana can edit doc 42" is itself a row that has to live somewhere, with its own primary key, its own lifecycle, and its own query path — a full citizen of the schema, not a flag.

## Modeling it

### Wrong model #1: a global role column

The instinct:

```sql
create table users (
  id uuid primary key default gen_random_uuid(),
  email text not null unique,
  role text not null default 'user' check (role in ('user', 'admin'))
);

create table documents (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid not null references users(id),
  title text not null,
  body text not null default ''
);
```

And the check, scattered through the codebase, looks like:

```ts
if (user.role === 'admin' || document.ownerId === user.id) {
  // allow edit
}
```

This survives exactly until the first real sharing request: "let Dana edit the Q3 budget doc, but she should only be able to *view* the hiring plan." There is no column on `users` that can hold two different answers for two different documents at once. A single `role` field is a statement about the user in the abstract; the product needs a statement about the user *with respect to a specific resource*, and no amount of enum values fixes that, because the mismatch is structural, not a vocabulary shortage.

Watch what a real team does next, because it's diagnostic. They don't redesign — they patch:

- `users.is_admin boolean` bolted on next to `role`, because "admin" started meaning three slightly different things.
- `users.can_edit_docs boolean`, a permission that isn't really global either, so it becomes "can edit docs *they were invited to*" — now enforced by yet another `if`, somewhere else.
- A hardcoded special case for the owner (`document.ownerId === user.id`) that isn't even expressed in the same vocabulary as the role check next to it.

Six months in, "who can edit this document" cannot be answered by reading the schema. It can only be answered by reading every `if` statement in the codebase and hoping you found them all. That's the cost: not that the wrong model crashes on day one, it's that it quietly becomes unauditable, and unauditable permission systems are exactly where breaches live.

### Wrong model #2: permission enforced only in the component

The second wrong model doesn't touch the database at all — it lives entirely on the reader's home turf, the frontend:

```tsx
function DocumentToolbar({ doc, currentUser }: Props) {
  const canEdit = doc.ownerId === currentUser.id || currentUser.role === 'admin';
  return canEdit ? <EditButton /> : null;
}
```

This looks reasonable. It even looks *secure* — the button genuinely doesn't render for a viewer. But the server-side handler underneath it is this:

```ts
app.put('/documents/:id', async (req, res) => {
  const doc = await db.query.documents.findFirst({ where: eq(documents.id, req.params.id) });
  await db.update(documents).set({ body: req.body.body }).where(eq(documents.id, doc.id));
  res.send(doc);
});
```

Nothing in that handler checks who's calling. The Edit button being hidden proves nothing about whether `PUT /documents/42` is protected, because an attacker never clicks your button — they read the button's `onClick`, find the URL and method it calls, and send that request directly:

```bash
curl -X PUT https://app.example.com/api/documents/42 \
  -H "Cookie: session=<danas-cookie-but-she-is-only-a-viewer>" \
  -H "Content-Type: application/json" \
  -d '{"body": "Dana was never given edit access to this."}'
```

That request succeeds. Dana just edited a document she can only view, using nothing more exotic than curl. This is an IDOR — an Insecure Direct Object Reference — and it's arguably the single most common real-world authorization bug, because the demo always passes: the person testing the app is logged in as themselves, clicks their own buttons, and everything looks fine. The bug lives entirely in the path nobody clicked.

> **Common misconception:** "The button is hidden, so it's protected." Hiding a control is a UI convenience for well-behaved clients. It is not a security boundary. The only place a "no" can be enforced is the server, because the server is the only layer that can't be bypassed by sending a raw HTTP request instead of clicking through your UI.

### The real model: membership plus per-document shares

The tell that you're looking at a real entity, not a field: can you imagine a *column* on the relationship? "Dana can edit doc 42, and she got that access on March 3rd, and it came from a direct share rather than her workspace role." That sentence has three facts that don't belong to Dana and don't belong to the document — they belong to the pairing of the two. That's your third table.

Two levels of grant, because real products need both a coarse default (everyone on the team can at least see team docs) and a fine override (this one document is shared more narrowly):

```sql
create table users (
  id uuid primary key default gen_random_uuid(),
  email text not null unique,
  created_at timestamptz not null default now()
);

create table workspaces (
  id uuid primary key default gen_random_uuid(),
  name text not null
);

create table workspace_members (
  workspace_id uuid not null references workspaces(id) on delete cascade,
  user_id uuid not null references users(id) on delete cascade,
  role text not null check (role in ('viewer', 'editor', 'admin')),
  joined_at timestamptz not null default now(),
  primary key (workspace_id, user_id)
);

create table documents (
  id uuid primary key default gen_random_uuid(),
  workspace_id uuid not null references workspaces(id) on delete cascade,
  owner_id uuid not null references users(id),
  title text not null,
  body text not null default '',
  created_at timestamptz not null default now()
);
create index documents_workspace_idx on documents(workspace_id);

create table document_shares (
  document_id uuid not null references documents(id) on delete cascade,
  subject_id uuid not null references users(id) on delete cascade,
  role text not null check (role in ('viewer', 'editor')),
  granted_at timestamptz not null default now(),
  primary key (document_id, subject_id)
);
create index document_shares_subject_idx on document_shares(subject_id);
```

`workspace_members` is your coarse role — team membership grants a baseline. `document_shares` is the fine override — a specific person shared into a specific document at a specific level, independent of their workspace role. Both are composite-keyed on the pairing that actually owns the fact (`workspace_id, user_id`; `document_id, subject_id`), because that pairing *is* the entity, and the primary key should say so — a surrogate `id` on either table would let the same person be granted the same document twice with two different roles and no constraint to stop it.

Now you need a **resolution order**, because a document can be reachable through more than one path at once — the owner, a direct share, and workspace membership can all apply to the same person on the same document, and they don't always agree. The rule this lesson uses: **direct share beats workspace role beats nothing**, and owner always wins outright. State it as data, not as scattered logic:

```sql
-- Resolve Dana's effective role on one document, in one query.
select
  case
    when d.owner_id = $2 then 'owner'
    when ds.role is not null then ds.role
    when wm.role is not null then wm.role
    else null
  end as effective_role
from documents d
left join document_shares ds on ds.document_id = d.id and ds.subject_id = $2
left join workspace_members wm on wm.workspace_id = d.workspace_id and wm.user_id = $2
where d.id = $1;
```

`coalesce`-shaped `case` expression, ordered exactly by the priority you decided: owner, then direct share, then workspace membership, then nothing — and "nothing" is a real, deliberate answer, not an absence of code. This is **deny by default**: if none of the three paths resolves, the caller gets no access, full stop, and a new share type someone adds next quarter that nobody wires a check into still resolves to `null` and denies rather than silently allowing.

(If you know EF Core: `document_shares` and `workspace_members` are exactly the shape of two independent navigation-property join entities off `User`, and the `case` expression is the LINQ you'd write to project an effective-permission DTO from both — the SQL just makes the resolution order explicit instead of implicit in C# branching order.)

```mermaid
erDiagram
    USERS ||--o{ WORKSPACE_MEMBERS : "belongs to workspaces"
    WORKSPACES ||--o{ WORKSPACE_MEMBERS : "has members"
    WORKSPACES ||--o{ DOCUMENTS : "contains"
    USERS ||--o{ DOCUMENTS : "owns"
    USERS ||--o{ DOCUMENT_SHARES : "is granted access via"
    DOCUMENTS ||--o{ DOCUMENT_SHARES : "is shared through"

    USERS {
        uuid id PK
        text email
    }
    WORKSPACES {
        uuid id PK
        text name
    }
    WORKSPACE_MEMBERS {
        uuid workspace_id PK,FK
        uuid user_id PK,FK
        text role
    }
    DOCUMENTS {
        uuid id PK
        uuid workspace_id FK
        uuid owner_id FK
        text title
    }
    DOCUMENT_SHARES {
        uuid document_id PK,FK
        uuid subject_id PK,FK
        text role
    }
```
*Two independent grant paths — workspace membership and direct document share — both resolve into one effective role, with owner and direct-share always taking priority over the coarser workspace default.*

## The flow, end to end

Trace what happens when Dana opens a document she was directly shared into as an editor, on her own workspace where her baseline role is viewer.

1. **Component mounts.** `DocumentEditor` renders, calls `GET /api/documents/42` with the session cookie attached automatically by the browser.
2. **Session middleware resolves identity.** Before the route handler runs, Fastify middleware reads the session cookie, looks up the session store, and attaches `req.userId = 'dana-uuid'`. This is authentication — establishing *who* is calling — and it happens once, before anything document-specific.
3. **The route hands off to a service function**, passing the resolved `userId` and the requested `documentId`. It never trusts a `userId` from the request body or query string — only from the session.
4. **The service resolves the effective role in the *same query* that fetches the document**, using the resolution SQL above (via Drizzle's raw SQL escape hatch, since this expression isn't naturally expressible as a builder chain):

```ts
async function getDocumentForUser(documentId: string, userId: string) {
  const [row] = await db.execute(sql`
    select
      d.id, d.title, d.body, d.owner_id,
      case
        when d.owner_id = ${userId} then 'owner'
        when ds.role is not null then ds.role
        when wm.role is not null then wm.role
        else null
      end as effective_role
    from documents d
    left join document_shares ds on ds.document_id = d.id and ds.subject_id = ${userId}
    left join workspace_members wm on wm.workspace_id = d.workspace_id and wm.user_id = ${userId}
    where d.id = ${documentId}
  `);

  if (!row || row.effective_role === null) return null;
  return row;
}
```

   This is the load-bearing design choice of the whole lesson: fetching the document and resolving permission are **one query**, not "fetch, then check." If Dana has no path to this document at all, `row` either doesn't exist or `effective_role` is null — and the service treats both identically.
5. **The handler turns "no access" into a 404, not a 403.** This is deliberate: a 403 tells an attacker "this document exists, you're just not allowed to see it," which leaks the existence of a resource they may not even know is real. A 404 says "nothing here" either way, and the caller can't distinguish "doesn't exist" from "exists but isn't yours."

```ts
app.get('/api/documents/:id', async (req, res) => {
  const doc = await getDocumentForUser(req.params.id, req.userId);
  if (!doc) return res.status(404).send({ error: 'not_found' });

  const capabilities = {
    view: true,
    edit: doc.effective_role === 'owner' || doc.effective_role === 'editor',
    share: doc.effective_role === 'owner',
  };

  res.send({
    id: doc.id,
    title: doc.title,
    body: doc.body,
    capabilities,
  });
});
```

6. **The response carries a capabilities object**, computed from the *same* effective-role resolution that guarded the fetch — not re-derived in a second, parallel place. This matters: if the frontend independently reimplemented "is this an editor" logic, you'd have two sources of truth that can silently drift apart, which is exactly the two-place problem this seam exists to prevent.
7. **The component renders from `capabilities`, not from re-deriving the rule.** `DocumentEditor` doesn't ask "is my role editor or owner" — it asks "does `capabilities.edit` say yes," full stop:

```tsx
function DocumentEditor({ doc }: { doc: DocumentResponse }) {
  return (
    <div>
      <h1>{doc.title}</h1>
      {doc.capabilities.edit
        ? <RichTextEditor initialBody={doc.body} onSave={saveDoc} />
        : <ReadOnlyBody body={doc.body} />}
      {doc.capabilities.share && <ShareDialog documentId={doc.id} />}
    </div>
  );
});
```
8. **Mutation repeats the whole check.** `PUT /api/documents/:id` runs the identical `getDocumentForUser` resolution before writing anything — the capability object told the UI what to *render*, it never told the server what to *allow*. A cooperating client and an attacker running curl get exactly the same enforcement, because there's only one policy, evaluated twice: once to shape the response, once to gate the write.

```mermaid
sequenceDiagram
    participant C as DocumentEditor (React)
    participant S as Session middleware
    participant H as Route handler
    participant Q as effective-role query
    participant DB as Postgres

    C->>S: GET /api/documents/42 (cookie)
    S->>H: req.userId = "dana-uuid"
    H->>Q: getDocumentForUser(42, dana-uuid)
    Q->>DB: SELECT doc + resolved role (owner > share > workspace > null)
    DB-->>Q: row (effective_role = 'editor')
    Q-->>H: doc + role
    H-->>C: 200 { title, body, capabilities: { edit: true, share: false } }
    C->>C: render RichTextEditor because capabilities.edit
    C->>H: PUT /api/documents/42 { body }
    H->>Q: getDocumentForUser(42, dana-uuid) again
    Q-->>H: effective_role = 'editor' → allow write
    H-->>C: 200 saved
```
*Permission is resolved once, in the query layer, and consumed twice — to shape what renders and to gate what's allowed to write.*

## What's actually important here

**Expensive to reverse:**
- **The permission model's shape** — that access is a relationship (workspace membership, document share) rather than a property of the user. Retrofitting this after `users.role` has calcified across a codebase means finding and rewriting every scattered `if`, and you will not find them all on the first pass.
- **The resolution order** (owner > direct share > workspace role > deny) — once documents exist whose access depends on this order, changing it silently changes who can see what. Get the priority right before real data depends on it.
- **The 403-vs-404 leak decision.** Whichever you pick, every endpoint must do it consistently, or an attacker can distinguish "not yours" from "doesn't exist" by noticing which error code shows up — which itself leaks information you meant to hide.
- **Where the check runs relative to the fetch.** Once "fetch, then maybe check" ships, every future endpoint copies the pattern by example, and IDOR becomes the house style.

**Cheap to change later:**
- The session mechanism — cookie-based sessions today, a token scheme later; identity resolution is a swappable layer sitting *above* the permission model, not inside it.
- Which RBAC library or hand-rolled `can()` helper you use to compute the capability object — the shape of the capabilities response and the resolution SQL is the contract; the code that builds it is an implementation detail.
- The exact vocabulary of workspace roles (`viewer`/`editor`/`admin` vs. something richer) — as long as the resolution order and deny-by-default posture hold, adding a role is a `check` constraint edit, not a redesign.

## The workflow (copy this)

1. Name every resource that needs access control, and ask: is permission ever contextual to a *specific instance* of this resource, or is it always global? If contextual even once, it's a relationship, not a user field.
2. Enumerate the grant paths that can reach a resource (ownership, direct share, group/workspace membership, public link, etc.) and write down their priority order explicitly, in words, before writing SQL.
3. Model each non-owner grant path as its own table, keyed on the pairing it represents (composite primary key on the two foreign keys), not a surrogate id.
4. Write the single query that resolves "effective access" across all paths in priority order. This query is the policy. There should be exactly one of it.
5. Decide your leak posture (403 vs 404) once, for the whole system, and apply it everywhere a permission check fails.
6. Wire every read and every write through the same resolution query — never fetch first and check second.
7. Derive a capabilities object from the resolution result and ship it in the response; make the frontend render from it instead of re-implementing the rule.
8. Prove it: hit the mutation endpoint directly with a caller who has no grant path, and confirm it fails the same way the hidden button implied it would.

## Produce the artifact

Design permissions for a shared calendar system: people belong to a team, teams have calendars, individual events can be shared with specific people at "can view" or "can RSVP" granularity, and a calendar has an owner who can delete it outright.

Produce:
1. The wrong model you'd be tempted to write first (a role column, or a client-side-only check) and the specific request that breaks it.
2. Real DDL for the team-membership table and the per-event share table, with composite keys.
3. The one resolution query that computes effective access to a single event, in priority order, for a given user.
4. The response shape (including a capabilities object) that `GET /events/:id` returns, and one sentence on what your API returns when access resolves to nothing.

## Pitfalls

- **Checking role, not permission-on-this-object.** "Is the caller an editor" (role-type check) is not "is the caller an editor of *this* document" (object-level check). RBAC alone answers the first question; only a resolution query scoped to the specific resource answers the second.
- **Trusting a client-supplied identifier for the actor.** Never read `userId` from the request body or a query param to decide access — only from the authenticated session. A client that can name its own identity can grant itself anything.
- **Computing capabilities from a second, hand-written check.** If the response's `capabilities.edit` is computed by different logic than the one guarding the `PUT` handler, they will eventually disagree, and the disagreement is either a confusing UI bug or a security hole, depending on which direction it drifts.
- **Unguessable IDs as a substitute for authorization.** A UUID instead of a sequential integer raises the cost of guessing a document id; it enforces nothing. IDs leak through logs, referrer headers, and shared links routinely — treat every "fetch by id" path as needing its own check regardless of how hard the id is to guess.
- **Forgetting the owner is also a grant path.** If ownership isn't folded into the same resolution query as shares and membership, you end up with two different code paths that both claim to answer "can edit," which is the two-place problem all over again, just moved server-side.

## Terms used

Entity, relationship, cardinality, composite key, foreign key, referential integrity, join table, CHECK constraint, index, DTO, response shape, service layer, ownership predicate, authorization seam, deny-by-default, IDOR, effective role, capability object.

## Going deeper

- **[Permissions in Practice, L04 — Check at the Query Layer](../../permissions-in-practice/lessons/L04-check-at-the-query-layer.md)** — this lesson's central move (resolve the fetch and the permission in one query) is that ladder's highest-leverage rung, worked out in more depth and with the scoped-repository pattern that generalizes it.
- **[Permissions in Practice, L05 — IDOR & Broken Object-Level Authorization](../../permissions-in-practice/lessons/L05-idor-broken-object-authorization.md)** — go here for the full anatomy of the curl-past-the-button attack this lesson demonstrated, plus its sibling bug (BFLA) on privileged actions rather than objects.
- **[Permissions in Practice, L07 — Capability Endpoints](../../permissions-in-practice/lessons/L07-capability-endpoints.md)** — the `capabilities` object this lesson hands the frontend is a first taste of this pattern; that lesson covers batching it across list responses without an N+1 permission explosion.
- **[Authorization, L3 — RBAC: Roles, Permissions, and the Grant](../../authorization/_index.md)** — for the deeper model-selection question this lesson assumed an answer to: when workspace roles alone start ballooning into a role per exception, that's the ladder that names the failure and the ABAC/ReBAC alternatives.
- **[Web Auth & Identity, _index.md](../../web-auth/_index.md)** — this lesson assumed a session cookie already resolves to a trustworthy `userId`; that ladder covers how that identity is established and kept safe in the first place.
- **[Data Modeling & Consistency, Rung 1 — Entities, Attributes, Relationships](../../data-modeling/_index.md)** — for the general principle behind "the join table is an entity," which this lesson applied specifically to permission grants.

## Check yourself

<details>
<summary>1. Why does a single `users.role` column fail as a permission model the moment sharing exists — what's the structural reason, not just "it doesn't have enough values"?</summary>

Because permission is a fact about a *pairing* (this user, this specific resource), and a column on `users` can only ever hold one value per user, independent of which resource is being asked about. No amount of additional enum values fixes a field that structurally can't vary per-resource — you need a separate row per (user, resource) pairing, which means a separate table.
</details>

<details>
<summary>2. Why is "hide the Edit button" not a security control, even though it looks like it works in the demo?</summary>

Because an attacker doesn't use your UI — they read the network request the button would have made and send it directly with a tool like curl, bypassing the component entirely. The button controls what renders; only a server-side check on the endpoint controls what's allowed. The demo passes because the person testing it clicks through the UI like a normal user, which is exactly the path that was never at risk.
</details>

<details>
<summary>3. Why does this lesson resolve the document fetch and the permission check in one query instead of "fetch the document, then check if the user is allowed"?</summary>

Because "fetch first, check second" requires every future call site to remember to add the check after the fetch — and IDOR is precisely what happens when one call site forgets. Folding the check into the fetch itself (as a join condition) makes the unauthorized row structurally impossible to load in the first place, so there's no unauthorized object left over to accidentally return.
</details>

<details>
<summary>4. Why return 404 instead of 403 when a user lacks any access path to a document — and why does the choice have to be applied consistently everywhere?</summary>

A 403 confirms the resource exists but is off-limits, which leaks its existence to someone who may not otherwise know it's there. A 404 claims nothing exists either way. Whichever you pick, if some endpoints leak via 403 and others hide via 404, an attacker can use that inconsistency itself as a signal, distinguishing "doesn't exist" from "exists but not yours" by which status code comes back — defeating the point of choosing one in the first place.
</details>

<details>
<summary>5. Why does the frontend read a `capabilities` object from the response instead of computing `canEdit` itself from the user's role?</summary>

Because if the frontend re-implements the permission rule locally, you now have two independent places computing "can this user edit" — the server's enforcement check and the client's rendering logic — and the moment they diverge, either the UI over-promises an action the server will refuse, or it hides an action the server would have allowed and nobody ever writes the missing check. Shipping the server's own answer as a capabilities object keeps there being exactly one source of truth.
</details>

## TL;DR

Permission is a relationship, not a property — the moment "can Dana edit this" can have a different answer for two different documents, it needs its own table keyed on the (user, resource) pairing, not a field on `users`. A hidden Edit button proves nothing; the only enforcement that counts happens server-side, on every request, independent of what the UI rendered. Resolve access in the *same* query that fetches the resource, in an explicit priority order (owner beats direct share beats coarse membership beats nothing), so an unauthorized row is never loaded rather than loaded-then-checked. Ship that resolved answer to the client as a capabilities object instead of letting the frontend guess the rule for itself — one policy, read twice.

---

Previous: [L04 — Booleans Lie: Modeling State, Transitions, and Overlap](./L04-state-machines-and-illegal-states.md)
Next: [L06 — The Past Is Data: Events, Audit, and Why Deletes Are a Lie](./L06-time-history-and-append-only.md)
