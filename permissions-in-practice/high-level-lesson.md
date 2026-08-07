# Permissions in Practice — High-Level Lesson
> The full-stack authorization seam, standalone: one policy source of truth on the server driving both data-layer filtering and UI capabilities, in ten parts.

This is a self-contained mini-course. It doesn't assume you have the other lessons in this ladder open, though it climbs the same ten rungs they do. If you already know the *models* of authorization — RBAC, ABAC, ownership, tenancy — this is the layer above that: not "what are the rules," but "where do the checks actually live, and how do you stop the UI and the server from disagreeing about them." Read it end to end once, then use it as something to talk through out loud — each part ends with questions you should be able to answer without looking back.

The whole course is one argument, repeated at increasing altitude: **an app answers "what may this user do?" in more than one place, and unless you deliberately force those places to share one brain, they will silently disagree, and the disagreement is where real breaches live.** Part 1 names that problem. Parts 2 through 6 build the server-side wall properly — deny-by-default, one policy function, checks pushed down to the query, the IDOR bug this prevents, and how real decisions compose from several independent scopes. Part 7 crosses to the client side and shows how to give the UI truthful information without letting it re-derive the rules itself. Part 8 proves the two sides can't drift. Part 9 is how you test all of this adversarially. Part 10 zooms out to the whole thing as one architectural invariant you could draw on a whiteboard and defend to an auditor.

---

## Part 1 — The Two-Place Problem

**Handle: The button and the endpoint are two faces of one coin — mint it once.**

Every authenticated app answers the same question twice, in two different places, at two different times, on two different machines. The UI answers it first: should this "Delete" button render, should this menu item be enabled, should this route even be navigable for this user. Then, later, when the request actually leaves the browser, the server answers the exact same question again, or is supposed to: does this user actually get to delete this thing.

These aren't two questions. They're one question, asked by two consumers. The trouble starts the moment somebody writes the answer down twice — once as UI logic, once as server logic — because now there are two rulebooks, and nothing forces them to agree tomorrow just because they agree today. Think of two bouncers at a club: one at the door checking "are you 21," one at the bar checking again before pouring a drink. If they're working from separately-maintained lists, eventually one of them is wrong, and which direction it's wrong in matters enormously.

If the UI is *stricter* than the server — hiding something the server would actually allow — that's a usability bug. Annoying, but safe, because the server is still the wall. If the UI is *looser* than the server — showing a button that leads to a request the server rejects — worst case is a confusing 403 on click. But there's a third, genuinely dangerous case hiding behind that one: the UI hides an action, the team quietly starts treating "hidden in the UI" as equivalent to "blocked," and nobody ever gets around to writing the actual server-side check. Now the only thing standing between an attacker and that action is whether they happen to open dev tools. They will.

That's the core reframe this whole course builds from: **the UI is a hint. The server is a wall. Confusing which is which is the seed of nearly every authorization bug you'll ever chase down.** The UI runs on hardware the user controls — a browser tab, a phone's memory — so anything it decides can be inspected, edited, or bypassed with nothing fancier than opening dev tools or firing a raw HTTP request. The server runs on hardware you control, so it's the only place a "no" can be made real — but only if it actually re-derives the answer independently, every time, rather than trusting anything the client claims about itself.

There's a subtler version of this same problem worth flagging early, because you'll meet it again by name in Part 4: even *within* "the server," there can be more than one place a check needs to happen. A route-level guard that says "is this user an admin" answers a different, coarser question than "can this specific user see this specific row." Passing the first doesn't guarantee the second holds. For now, just notice that the seam isn't strictly "frontend versus backend" — it's "any two independent implementations of the same rule," and that can happen entirely inside your backend if you have both a REST API and a GraphQL API, or a web backend and a separate mobile backend, each hand-rolling its own copy of "can this user edit this document."

**Worked example.** A SaaS app has an "Approve Invoice" button, shown only to users with the `finance` role. Click it, and the browser fires `POST /invoices/42/approve`. Trace that one click end to end: the React component checks `user.role === 'finance'` before rendering the button — that's rule copy #1, living in a `.tsx` file. The request goes out. On the server, the Express route handler for `/invoices/:id/approve` checks `req.user.role === 'finance'` again — rule copy #2, living in a route file. Today, these two checks happen to agree, because they were written in the same sprint by the same engineer. Eighteen months from now, a new "controller" role gets added that should also approve invoices under $500. The engineer updates the UI dropdown-visibility logic (so controllers see the button) but the ticket doesn't mention the server route, and nobody re-reads that file. The button now appears for controllers. The server still 403s them — the safe failure. Six months after *that*, a different engineer, debugging a complaint that "controllers can't approve invoices even though the button is right there," "fixes" it by loosening the *server* check to `role === 'finance' || role === 'controller'` — with no amount limit, because the amount-limit rule only ever lived in someone's head, not in either rulebook. Now controllers can approve invoices of any size. Nobody wrote a vulnerability. Two rulebooks just quietly stopped agreeing, the way they always eventually do.

**Self-quiz.**
1. A "Delete" button is disabled in the UI for non-admin users. Does that alone protect the delete action? Why or why not?
2. Why is "we'll unify the two rulebooks later" a plan that reliably fails, even when everyone involved has good intentions?
3. Give an example of the two-place problem that has nothing to do with frontend versus backend.

---

## Part 2 — Deny by Default

**Handle: No rule means no — the wall refuses everyone the policy didn't explicitly let in.**

Once you accept that the server is the only real wall, the next question is what that wall does when it doesn't know the answer. An attacker never uses your interface — they send raw HTTP from a script, so any control that exists only in the browser protects nothing against them. That much follows directly from Part 1. What Part 2 adds is a posture for the server side itself: when a permission lookup comes back empty, or errors, or times out, or simply nobody ever wrote a rule for this new endpoint — what happens?

There are exactly two possible defaults, and they are not symmetric in risk. **Fail open** means "if I can't determine the answer, allow it." **Fail closed** means "if I can't determine the answer, deny it." Fail-open code looks something like `if (!policy) return allow` or a guard clause that only *blocks* on an explicit deny, silently permitting everything else. It works fine every day the permission service is healthy and every rule has been written — and then one flaky dependency, one forgotten rule, one new endpoint nobody wired a check into, and it fails silently *toward* granting access to everyone. Fail-closed code inverts that: absence of a rule, an error mid-lookup, an ambiguous state — all of it resolves to "no." The failure mode becomes an outage (visible, page-worthy, gets fixed fast) instead of a breach (invisible until someone finds it, possibly the hard way).

This is deny-by-default, and it has a precise operational tell you can check on any codebase: does a permission check that returns nothing, throws, or times out result in access being granted or refused? If granted, you have a live landmine sitting in your dependency graph, waiting for the day the permission service has a bad five minutes. Deny-by-default doesn't just apply to individual guard clauses — it's the same idea scaled to the whole system. For any (subject, action, resource) triple you have not explicitly granted, the answer the system gives is "no." A brand-new endpoint someone ships next quarter and forgets to attach a policy check to should, by construction, refuse *everyone* — a loud, obvious bug that gets caught in the first QA pass — rather than quietly admitting everyone, a bug that only surfaces when someone notices unexpected data access, usually much later and usually the hard way.

Least privilege is the goal-shaped version of the same idea: grant the minimum access necessary. Deny-by-default is how you make the *code* honor that goal even when a human forgets to write a rule, which they eventually will, because humans forget things and codebases grow faster than anyone's mental model of them.

**Worked example.** Consider two ways to write the same route guard.

Fail-open (dangerous):
```js
async function requirePermission(user, action, resource) {
  const rule = await policyStore.lookup(user, action, resource);
  if (rule && rule.deny) return false; // only blocks on explicit deny
  return true; // everything else — including lookup failure — passes
}
```
If `policyStore.lookup` throws because the policy service is down, the `await` rejects, and depending on how the surrounding code handles that exception, it's entirely possible the route just... proceeds, because nothing in this function's logic path explicitly denies on error. A five-minute blip in a downstream service becomes a five-minute window where every guarded action in the app is open to everyone.

Fail-closed (correct):
```js
async function requirePermission(user, action, resource) {
  try {
    const rule = await policyStore.lookup(user, action, resource);
    return rule?.allow === true; // must be an explicit, positive allow
  } catch {
    return false; // any failure denies
  }
}
```
Now the same outage produces 403s across the app — a bad five minutes for users, an obvious, loud, on-call-paging five minutes for you — instead of a silent five-minute window where the wall simply wasn't there. Nobody chooses between "outage" and "no problem." They choose, whether they realize it or not, between "outage" and "breach," and only one of those is the safe failure.

**Self-quiz.**
1. What's the operational test for whether a piece of authorization code fails open or fails closed?
2. Why is a forgotten policy check on a new endpoint more dangerous under fail-open than under fail-closed, even though in both cases someone forgot something?
3. How does "deny by default" relate to the principle of least privilege — are they the same thing?

---

## Part 3 — One Policy, One Source of Truth

**Handle: One `can()` to rule them all — every layer asks the same oracle, so every layer gets the same answer.**

Part 1 named the two-place problem. Part 3 is the actual structural fix, and everything from here to the end of the course depends on it. The two-place problem is only solvable if the two places call the *same code* — not two independently-maintained implementations that happen to agree today. That means refusing to scatter `if (user.role === 'admin')` and `if (order.userId === user.id)` inline across route handlers, service methods, and React components, and instead centralizing every permission decision behind one server-side function. Conventionally you'd call it `can(subject, action, resource)` — some stacks call it a policy object, an "ability," a guard, or route it through a policy-as-code engine — but the name matters less than the shape: **there is exactly one place in your entire system where "may Alice publish this article?" gets computed, and every consumer of that answer calls into it rather than re-deriving it.**

The enforcement path calls `can()` before mutating anything. The query layer (Part 4) calls it, or a scope it produces, to filter what rows even get returned. The capability layer (Part 7) calls it to tell the client what to render. A background job that acts on a user's behalf calls it before touching their data. Because there's exactly one implementation of the rule, there is exactly one answer — the seam cannot drift by construction, because there's no second copy of the logic left to drift *from*.

There's a second payoff beyond just "no drift," and it's what makes the later, more advanced rungs of this course possible at all: centralizing the policy makes it *legible and testable as a unit*. You can read the entire authorization surface of your application in one module instead of grepping a hundred call sites scattered across routes and components. You can review a policy change as a single focused diff instead of hunting down every place a rule might be duplicated. You can unit-test the decision function directly, with no HTTP server, no browser, no database fixtures beyond what the function itself needs — just call `can(fakeUser, 'edit', fakeDocument)` and assert the boolean. Part 9's entire testing strategy leans on this: you cannot write a clean authorization test matrix against logic that's smeared across forty files.

None of this is about a specific library. Pundit, CASL, Oso, a hand-rolled module with a big switch statement, a policy-as-code sidecar like OPA — any of them can serve. What matters is the *shape*: decisions computed in exactly one place, and every other layer of the app reduced to "gather the inputs, ask `can()`, obey the answer, nothing more." Keep the function itself pure and dependent only on trusted inputs — the authenticated subject (from a session or token, never from something the client claims about itself), the resource (loaded from your own trusted data store), and the action being attempted. If `can()` stays that disciplined, everything built on top of it in the rest of this course composes cleanly. If it starts reaching out to make its own untrusted assumptions, or gets forked "just this once, for one screen," the whole architecture built on top of it inherits that crack.

**Worked example.** Before centralizing, a codebase might have this scattered across three files:

```js
// routes/articles.js
if (req.user.role !== 'editor' && req.user.id !== article.authorId) {
  return res.status(403).send();
}

// services/publishArticle.js
if (user.role === 'admin' || (user.role === 'editor' && article.status === 'draft')) {
  publish(article);
}

// components/ArticleActions.tsx
{(user.role === 'editor' || user.id === article.authorId) && <PublishButton />}
```

Three independent statements of "roughly" the same rule, none identical, none calling the others, each one a separate place a future edit can introduce a mismatch (notice the route check and the service check don't even agree with each other — the route allows the author, the service doesn't check authorship at all). After centralizing:

```js
// policy/articles.js
function can(user, action, article) {
  if (action === 'publish') {
    return user.role === 'admin'
      || (user.role === 'editor' && article.status === 'draft')
      || (user.id === article.authorId && article.status === 'draft');
  }
  // ...other actions
  return false; // deny by default (Part 2) inside the policy itself
}

// routes/articles.js
if (!can(req.user, 'publish', article)) return res.status(403).send();

// services/publishArticle.js
if (!can(user, 'publish', article)) throw new ForbiddenError();

// components/ArticleActions.tsx
{capabilities.canPublish && <PublishButton />}  // see Part 7 for where this comes from
```

Now there is one rule, stated once, and three call sites that each ask the same oracle. Change the rule — say, allow a `senior-editor` role to publish anything regardless of draft status — and you change it in exactly one function, and every consumer picks it up automatically.

**Self-quiz.**
1. What specific property of a scattered, "written three times" policy makes drift not just possible but effectively inevitable?
2. Why does centralizing the policy function make Part 9's testing strategy dramatically easier, beyond just "fewer places to look"?
3. What does it mean for `can()` to stay "pure," and why does that matter for everything built on top of it?

---

## Part 4 — Check at the Query Layer

**Handle: Authorization is a `WHERE` clause, not an afterthought — scope the query and the unauthorized row never loads.**

Now push the policy down to where it actually needs to bite. A route-level check — middleware that asks "is this caller an editor?" — only answers a *class* question: can this kind of user hit this kind of endpoint at all. It cannot answer the question that actually matters to security: "may this caller read *this specific* order?" — because at the moment the route guard runs, the specific object hasn't even been loaded yet. The guard has no idea whose order #123 is; it only knows the caller is *an* editor, and most editors are editors for *some* order.

This gap produces the single most common broken shape in real codebases: authenticate the user, confirm the `order:read` role at the route, then `findById(123)` straight from the URL parameter, and return whatever comes back. Every step in that sequence looks correct in isolation. The role check passes. The fetch succeeds. The response goes out. And it might be a complete stranger's order, because nothing in that chain ever asked "does order 123 belong to a scope this caller is allowed to touch."

The structural fix is to relocate the check from the route down to the data access itself, and to change its *shape* from an `if` you might remember to add, into a filter the fetch structurally cannot happen without. Instead of "fetch order 123, then hope to check ownership afterward," you write "fetch order 123 that belongs to this caller's org and is owned-or-shared to this caller" as one query: `WHERE id = 123 AND org_id = :callerOrgId`. If the row doesn't satisfy that predicate, the query returns nothing — not a redacted object, not a 403 with a helpful message, nothing. As far as the caller can tell, the row simply doesn't exist. Authorization stops being a decision the route *makes about* the data after fetching it, and becomes a constraint the fetch itself always carries — a `WHERE` clause, not an afterthought.

This is the highest-leverage structural move in the whole course, for one reason: it makes the *safe* path the *only* path. A scoped repository function — `getOrder(id, callerScope)` where `callerScope` is a required argument, not optional — means a brand-new engineer who has never heard of your tenancy model, writing a script at 2am to "just check one thing," still cannot accidentally write an unscoped read, because there is no unscoped function sitting there to call. Compare that to "fetch-then-filter" — `const row = await db.findById(id); if (row.orgId !== caller.orgId) throw 403` — which works fine today, but leaves the dangerous unscoped fetch sitting right there in the code, one refactor or one copy-paste-without-the-`if` away from becoming a live vulnerability. Query-layer scoping doesn't just fix today's bug; it removes the *material* the next bug would have been built from.

It also composes upward for free. List endpoints get filtering automatically — you return exactly the rows the scope allows, not "all rows, then a post-filter step someone has to remember to add." Single-object endpoints get their ownership check as a side effect of the fetch succeeding at all, rather than as a separate step. And it feeds directly into Part 5, because query-layer scoping is precisely the structural cure for the bug class that rung names.

A route-level check for coarse action-type still has real value — it's a cheap, early rejection for "this user can never call this endpoint type at all," and it saves you from doing scoped-query work for requests that were never going to succeed. The point isn't that route checks are wrong; it's that object-level authorization specifically belongs at the query, not the router, and route checks alone cannot substitute for it.

**Worked example.** Route-level only (broken):
```js
router.get('/invoices/:id', requireRole('finance'), async (req, res) => {
  const invoice = await db.invoices.findById(req.params.id); // unscoped!
  res.json(invoice);
});
```
Any authenticated `finance`-role user can read *any* invoice from *any* org by changing the ID in the URL. The role check passed; the object was never checked.

Query-layer scoping (correct):
```js
// repository — scope is a required argument, not optional
async function getInvoice(id, callerScope) {
  return db.invoices.findOne({
    where: { id, orgId: callerScope.orgId },
  });
}

router.get('/invoices/:id', requireRole('finance'), async (req, res) => {
  const invoice = await getInvoice(req.params.id, req.user.scope);
  if (!invoice) return res.status(404).send(); // same 404 whether missing or not-yours
  res.json(invoice);
});
```
Now the only invoice this route can ever return is one whose `orgId` matches the caller's, because there is literally no code path in `getInvoice` that can produce anything else. Notice also the identical 404 for "doesn't exist" and "exists but isn't yours" — a distinct 403 for the second case would tell an attacker the ID was valid, a small but real information leak.

**Self-quiz.**
1. Why does a correctly-implemented route-level check still fail to prevent one caller from reading another caller's specific record?
2. What's the danger in the "fetch-then-filter" pattern (`findById` then an `if` check), even though it produces the same *correct* result as query-layer scoping today?
3. Why should "row doesn't exist" and "row exists but you can't see it" produce the identical response?

---

## Part 5 — IDOR & Broken Object-Level Authorization

**Handle: If you can read your neighbor's record by changing a number in the URL, the role check lied — ownership lives at the query.**

Part 4 built the cure; this rung names the disease, because it deserves its own name — it is consistently the #1 entry on the OWASP API Security Top 10, it is *everywhere* in production codebases, and it is uniquely dangerous because it *looks correct* when you read the code. **IDOR** — Insecure Direct Object Reference, which the API-security world now more precisely calls **Broken Object Level Authorization (BOLA)** — is what happens when an endpoint authenticates the user, confirms they hold some generically-appropriate role, reads an identifier straight off the request (a URL path segment, a query parameter, an ID buried in a JSON body), fetches that specific object, and returns or mutates it — without ever verifying the caller's relationship to *that particular instance*.

The reason it ships so often isn't carelessness in the way a typo is carelessness — it's that the code reads as *complete*. There's authentication. There's a role check. There's a fetch. There's a response. Every box a code reviewer scans for is checked. The demo works, because the developer testing it only ever looks at their own data, and their own data always passes their own scope by definition. The gap is invisible until someone deliberately tries an ID that isn't theirs — which is exactly what an attacker does, typically within minutes, by incrementing a number in the URL or swapping a UUID they saw in a shared link.

A common but mistaken "fix" is switching sequential IDs to unguessable UUIDs. This raises the *cost of guessing* — you can't just increment `42` to `43` — but it enforces exactly nothing, because it changes only how hard the ID is to find, not whether the server checks the caller's right to use it once found. And UUIDs leak constantly: through server logs, through `Referer` headers when a page links out, through screenshots and shared links, through the client-side JavaScript itself once it has the ID in memory. "Hard to guess" is never a substitute for "authorized" — treat it as zero defense and you'll size the real fix correctly.

The reason this rung sits directly on top of Part 4 is that query-layer scoping is the actual structural cure. If every fetch is scoped to the caller's org and ownership as a mandatory query constraint, then `/orders/123` for someone else's order returns nothing — IDOR becomes impossible *by construction*, not by a check someone remembered to write. But there's a companion failure worth knowing by its own name: **Broken Function Level Authorization (BFLA)**, where the *object*-level check is actually fine, but a privileged *action* — an admin-only endpoint, a bulk operation, an internal tool exposed by accident — has no action-level gate at all. This is often a brand-new endpoint nobody wired a policy check into, which is exactly the failure mode Part 2's deny-by-default posture exists to catch: fail-closed means that forgotten endpoint refuses everyone loudly, instead of admitting everyone silently.

The practical skill this rung certifies is the audit habit: enumerate every "fetch-by-ID" endpoint and every state-changing endpoint in a system, and for each one, name out loud the ownership/relationship check and the action-level check that must both hold. Then find the one endpoint quietly relying on the role check alone, with no object-level scope behind it — that's your IDOR, waiting.

**Worked example.** A file-sharing app has `GET /documents/:id/download`. The route checks `requireAuth` (are you logged in at all) and nothing else, then does:
```js
const doc = await db.documents.findById(req.params.id);
const fileStream = storage.read(doc.storageKey);
res.send(fileStream);
```
Any logged-in user — free tier, paid tier, doesn't matter — can download any document in the entire system by guessing or discovering IDs. There is no role check to even *look* wrong; the object-level check is simply absent. The audit habit catches this: walk the route table, find `/documents/:id/download`, ask "what proves the caller may access *this* document," and the honest answer is "nothing does." The fix is Part 4's pattern: `getDocument(id, callerScope)` where the query requires the caller to be the owner, a collaborator, or a member of the document's org — turning "any logged-in user" into "only users the query's `WHERE` clause admits."

**Self-quiz.**
1. Why does switching from sequential integer IDs to UUIDs fail to actually fix an IDOR vulnerability?
2. Why is IDOR unusually easy to ship compared to other classes of bugs — what makes the broken code *look* complete?
3. What's the difference between IDOR/BOLA and BFLA, and which earlier posture (Part 2) is most relevant to catching BFLA specifically?

---

## Part 6 — Composing Scopes: Role, Org, Resource

**Handle: Role ∧ org ∧ resource, every term from trusted state — one AND that's false denies the whole request.**

Real-world authorization decisions are almost never a single check. They're the *composition* of several independent scopes that all have to hold simultaneously. Break a realistic decision apart and you'll typically find three distinct questions layered on top of each other. **Role-scoped:** does the caller's role even permit this class of action — can an `invoice:approve` action be performed by someone with this role at all? **Org- or tenant-scoped:** does the target object live inside the caller's own organization, so that a legitimate admin of Org A can't reach into Org B just because they're "an admin"? **Resource-scoped:** does the caller specifically own this object, or hold an explicit grant, share, or membership on it, beyond just being in the right org?

The decision is the logical AND across all of them: deny if *any* one scope fails, no matter how convincingly the others pass. An admin role plus the wrong org still denies. The right org plus no personal grant on a private resource still denies. Every one of these terms has to be derived from *trusted server state* — the org from the authenticated session, ownership from the row you actually loaded, the role from your own policy store — never from a value the client supplied about itself. Trusting a client-supplied `tenantId` on a request is a one-line cross-tenant breach: an attacker just states the org they want to be treated as, and if your code takes their word for it, the entire scoping discipline collapses at the first term.

The scopes aren't redundant with each other, and it's worth being precise about why, because "we already check X, so we don't also need Y" is exactly the reasoning that leaves a gap. Ownership without a tenant filter still leaks across organizational boundaries if two orgs ever reference overlapping object identifiers (not as rare as it sounds — think shared vendor catalogs, or objects created before a tenancy model existed). A tenant filter without an ownership check lets *any* member of an org read every colleague's private records, which might be fine for a shared team wiki and catastrophic for HR documents living in the same database. Each scope closes a distinct kind of leak; dropping any one of them re-opens exactly that kind.

This is also where Part 4's query-layer discipline and this rung's composition meet in practice: the cleanest implementation applies org scope and ownership scope as actual query constraints (baked into the `WHERE` clause, per Part 4), and reserves the role check for the coarse, cheap, early action-type gate at the route. And this composed predicate is precisely what Part 7's capability endpoints will evaluate to answer "what may this specific user do to this specific object" — so getting the composition right here is a prerequisite for everything that follows, not an isolated concern.

The intermediate skill this rung certifies is the ability to take a real-sounding business rule — "a team lead may reassign a ticket only within their own team, and only if the ticket isn't locked" — and decompose it cleanly into role (team lead) AND org/team-scope (within their own team) AND resource-scope (the ticket's team membership) AND resource-state (not locked), with every one of those four terms sourced from data the server itself trusts, not from anything the request claims.

**Worked example.** A project management tool has this rule: "A project manager can reassign a task to any teammate, but only within a project they manage, and only if the task isn't already marked `done`." Decomposed:

```js
function can(user, action, task) {
  if (action !== 'reassign') return false;

  const roleOk = user.role === 'project_manager';               // role-scoped
  const orgOk  = task.project.orgId === user.orgId;              // org-scoped
  const resourceOk = task.project.managerId === user.id;         // resource-scoped
  const stateOk = task.status !== 'done';                        // resource state

  return roleOk && orgOk && resourceOk && stateOk;               // AND, not OR
}
```
Notice each term is independently falsifiable, and any single `false` denies the whole request regardless of how strongly the others pass. A project manager (role ✓) in the right org (org ✓) who does *not* manage this specific project (resource ✗) is denied — even though "project manager" sounds like it should be enough, and in a role-only system it would be. That gap — role-only systems granting access based on job title rather than relationship to the specific object — is exactly what resource-scoping exists to close.

**Self-quiz.**
1. Why doesn't an org-scope check make a resource-scope (ownership) check redundant, or vice versa? Give the specific leak each one alone would allow.
2. Why is it dangerous to derive the org-scope term from a value the client includes in the request body, even if that value is usually correct?
3. Take the rule "an editor may publish an article only if they authored it or are a senior editor in the article's org, and the article is in draft status." Decompose it into its role / org / resource / state terms.

---

## Part 7 — Capability Endpoints

**Handle: Don't reimplement the rules in the client — ship the answers; the frontend reads flags, the server keeps the truth.**

Everything so far has been about the server side of the seam: denying by default, centralizing the policy, pushing checks to the query, closing IDOR, composing scopes correctly. Now cross to the other side, because the client genuinely, legitimately needs to know things before it sends a request — should the "Delete" button render at all, should "Approve" be greyed out, should the amount field on a paid invoice be editable. None of that can wait for a failed request to bounce back with a 403; that's a broken user experience, not a security boundary being exercised as intended.

The wrong way to give the UI that foreknowledge is to teach it the rules — to write `if (user.role === 'admin' || (user.role === 'editor' && doc.ownerId === user.id))` in a React component. The instant you do that, you've recreated Part 1's two-place problem one layer further up the stack, except now it's dressed as a performance or convenience decision rather than an obvious duplication. The server and the client can drift, and will, the same way any two independently-maintained rulebooks drift.

The fix is structural, the same way it was in Part 3: you don't solve this with a code-review reminder to "keep both places in sync." You solve it by making the second place impossible to build in the first place. The UI is not allowed to contain permission logic. Its only legal move is to call an endpoint that runs the *real* policy function — the exact same `can()` from Part 3 — against the real subject and the real resource, and read off whatever it says. This is a **capability endpoint**.

Two shapes cover almost every real case, and most systems need both. **Per-resource capabilities**, attached to a resource's own API response:
```json
GET /api/invoices/482
{
  "id": 482, "amount": 1200, "status": "paid",
  "capabilities": { "canView": true, "canEdit": false, "canRefund": true }
}
```
The UI renders the amount field read-only because `canEdit` is `false` — not because it independently reasoned out that paid invoices lock. If the business rule for "when can an invoice be edited" changes next quarter, it changes in exactly one function, and every client that reads it — web, mobile, an internal admin tool nobody remembers exists — picks up the new behavior on its next fetch, with zero redeploys.

**Global capabilities**, for UI chrome that isn't tied to any one record — should the Billing tab show in the nav at all, should "Invite teammate" appear anywhere:
```json
GET /api/me/capabilities
{ "canManageBilling": true, "canInviteUsers": true, "canViewAuditLog": false }
```
fetched once per session and re-fetched on events that could plausibly invalidate it (a role change, an org switch).

The non-negotiable property both shapes share: every boolean in that JSON came from calling the exact same policy function the enforcement path calls. A capability endpoint isn't a second opinion — it's the *first* opinion, published early so the client doesn't have to guess. The implementation should look like a thin, boring loop over real calls, never a "smarter," faster reimplementation:
```js
function buildInvoiceCapabilities(user, invoice) {
  return {
    canView:   can(user, "view", invoice),
    canEdit:   can(user, "edit", invoice),
    canRefund: can(user, "refund", invoice),
  };
}
```
The temptation to special-case the common outcomes for speed is real, especially once you're attaching this to a list of a hundred rows — resist it by batching the underlying decision and resolving relationships in bulk, not by forking the logic. A "faster" reimplementation is a second policy in a trench coat, and it will drift exactly like every other duplicated rule in this course has.

Hold the security line carefully here, because this is where teams get hurt. Capabilities are a rendering hint for a *cooperating* client — they answer "should I show this," never "should I allow this." An attacker doesn't cooperate; they'll call the mutation endpoint directly regardless of what the capability map said, so the enforcement check at write time must run again, independently, every single time, using the identical `can()` call. Never accept a capability value the client echoes back in a request body (`req.body.canEdit === true`) as evidence of anything — that's just client input wearing a permission-shaped costume, and it deserves exactly as much trust as any other client input, which is none until re-verified server-side.

**Worked example.** A document-sharing app has a `Document` with owner, editors, viewers, an org-admin override, and a `locked` state that blocks edits regardless of role. The capability builder:
```js
function buildDocCapabilities(user, doc) {
  return {
    canView:   can(user, "view", doc),
    canEdit:   can(user, "edit", doc),   // internally checks role AND !doc.locked AND org/resource scope
    canDelete: can(user, "delete", doc),
    canShare:  can(user, "share", doc),
  };
}
```
The frontend consumes this and deletes an entire block of prior logic: no more `const isEditor = doc.editorIds.includes(user.id); const canEdit = isEditor && !doc.locked;` scattered through the component tree. It becomes `{capabilities.canEdit && <EditButton />}`. When the product team later adds "org admins can always edit, even locked docs, for compliance review," that rule is added once, inside `can()`, and the UI needs no changes at all — the next fetch of `capabilities.canEdit` simply reflects the new rule.

**Self-quiz.**
1. Why is it wrong to describe a capability endpoint as "a cache of permissions"? What's the actual difference between caching a result and computing a shortcut?
2. A route handler contains `if (req.body.canEdit) { updateDoc(...) }`. What's broken, and what should replace it?
3. A capabilities response returns `canView: false` but the same JSON payload includes the document's full title and contents. What's actually wrong here, and which earlier part's mechanism should have prevented it?

---

## Part 8 — Killing Policy Drift

**Handle: If the button says yes, the endpoint must say yes — and a test, not a hope, is what guarantees it.**

Parts 3 and 7 make drift *structurally hard* — routing both the enforcement path and the capability path through one `can()` function means there's no second implementation sitting around waiting to diverge. But "hard" isn't "proven," and drift has a way of creeping back in through exactly the kind of shortcut that feels harmless in the moment: a capability response hand-computed for one particular screen because "it's just this one case," an enforcement check that grows an extra condition the capability builder never learned about, a new action the client starts showing before the server-side predicate for it is even fully wired up. None of these look like bugs when they're written. They look like small, reasonable, local decisions. **Policy drift** is the name for what happens when enough of those small local decisions accumulate: the capability answer and the enforcement answer start disagreeing, and the UI starts promising things the server refuses, or worse, hiding things the server would actually allow.

The advanced move at this rung is to stop treating "the two paths agree" as a design goal you hope holds, and start treating it as an **explicit invariant you assert with a test**: for every action on every resource, if the capability response says allow, the corresponding mutation endpoint must allow the identical request; if it says deny, the endpoint must 403. When both paths are genuinely wired to the same `can()` call, this is true by construction — the test isn't there because you doubt the architecture, it's there to catch the moment someone, under deadline pressure, re-forks the logic anyway. Tests exist precisely for the failure modes that don't announce themselves.

Concretely, this means two things have to be true at once. First, the enforcement point and the capability point need to reference the *same action identifiers* and the *same policy function* — not "conceptually the same rule, reimplemented," but literally the same function call, so the mapping between "what the capability checked" and "what the endpoint checked" is mechanical and traceable, not a matter of code review vigilance. Second, you write a consistency test: for a matrix of subjects and resources, hit the capability endpoint, then fire the actual mutation, and assert the two agree — every "allow" from the capability side is backed by a real "allow" from the enforcement side, and every "deny" is backed by a real 403.

That second half is worth sitting with, because it enforces the "capabilities are hints, not walls" contract from the *other* direction than Part 7 did. Part 7 said: don't let the client's echoed capability substitute for a server check. This rung says: prove that when the capability said deny, the server actually *would have* denied too — that hiding the button wasn't your only defense, dressed up to look like it had backup. A capability endpoint that says `canDelete: false` while the actual delete route has no real guard behind it isn't drift in the dangerous direction *yet* — but it's one refactor away from becoming exactly that, and the consistency test is what catches it before an attacker does.

This is genuinely the payoff of the whole course up to this point. Centralizing the policy (Part 3) and exposing it to the client faithfully (Part 7) were both worth doing on their own, but this rung is what lets you actually *trust* the result — change a rule in one place and know, because a test tells you so rather than because you hope so, that the button and the endpoint moved together.

**Worked example.** A consistency test for the invoice capability from Part 7:
```js
describe('capability/enforcement consistency: invoices', () => {
  const matrix = [
    { user: financeUser,  invoice: draftInvoiceOrgA },
    { user: financeUser,  invoice: paidInvoiceOrgA },
    { user: financeUser,  invoice: draftInvoiceOrgB }, // wrong org
    { user: viewerUser,   invoice: draftInvoiceOrgA }, // wrong role
  ];

  for (const { user, invoice } of matrix) {
    it(`agrees for ${user.role} on ${invoice.id} (${invoice.orgId})`, async () => {
      const caps = await getCapabilities(user, invoice);
      const editResult = await attemptEdit(user, invoice); // real mutation call

      if (caps.canEdit) {
        expect(editResult.status).toBe(200);
      } else {
        expect(editResult.status).toBe(403);
      }
    });
  }
});
```
This test doesn't assert *what* the rule is — it asserts that whatever the rule is, the two paths agree about it. If someone later adds a special case to the enforcement route ("also allow if the invoice was created in the last 5 minutes, for undo support") without updating `can()` itself — i.e., they bypass the shared policy function and hand-roll a condition directly in the route — this test starts failing the moment that condition diverges from what the capability builder reports, catching the drift in CI instead of in a security review six months later.

**Self-quiz.**
1. Why isn't "both paths call `can()`" by itself a guarantee that drift can never happen, even though it makes drift much harder?
2. What specific claim does the consistency test prove that Part 7's capability pattern alone does not?
3. A capability says `canDelete: false`, and the delete route has no actual guard — just a comment saying "// UI hides this button, should be fine." What's the risk, and how would this rung's test catch it before it becomes an incident?

---

## Part 9 — Testing Authorization

**Handle: Test what's refused, not what works — and make a policy-less endpoint fail the build, not the pentest.**

Authorization has a genuinely cruel property that no other kind of bug quite shares: **the happy path always passes.** A logged-in user sees their own data. The demo works. Every authorization bug — the forgotten check, the dropped tenant filter, the role field that's mass-assignable from a request body — lives exclusively in paths that nobody ever exercises during normal development or normal QA, because normal use never *tries* to access someone else's data. You cannot test authorization the way you test features, by driving the happy path and confirming the expected thing happens. The assertions that actually matter are the **negative** ones — the requests that must come back 403 or 404 — and those are exactly the requests a feature-focused test suite never thinks to send.

The core artifact for doing this properly is an **authorization matrix**: subjects crossed with resources and actions. Subjects should include, at minimum, the resource's owner, a peer in the *same* org who isn't the owner, an admin, a user in a *different* org entirely, and an unauthenticated caller. For each cell in that matrix, you deliberately populate a test and assert the expected outcome — and the cells that matter most, the ones production silently gets wrong most often, are the *denied* ones: the different-org user, the wrong-role peer, the anonymous caller. You back this with fixtures explicitly built to make cross-tenant and cross-user access *easy to attempt in a test* — two seeded orgs, two seeded users, objects belonging to one that the test tries to reach as the other — because if setting up that scenario is annoying, nobody will bother, and the exact gap that matters most goes untested. And every IDOR you ever find and fix earns a permanent regression test, because the missing scope that caused it has a way of growing back the next time someone touches that code path without knowing the history.

Two refinements separate an intermediate test suite from an expert one. First, make deny-by-default **executable**, not just a design principle someone remembers in code review. A CI check — a route inventory that fails the build the moment an endpoint ships with no policy binding attached, or a blunt-instrument test that hits every route unauthenticated and asserts none of them return 200 — turns "we should always add a check" from a hope into a gate that literally cannot be silently skipped. This is Part 2's fail-closed posture, automated: instead of relying on a human to notice a missing check, the build itself notices.

Second, know the **403-versus-404 decision** for what it actually is: a real information-disclosure choice, not a style preference. Returning 403 ("forbidden") on a resource the caller doesn't even know exists confirms that the ID they guessed or found was *valid* — it just wasn't theirs. Returning 404 for both "doesn't exist" and "exists but not yours" hides that distinction entirely. Neither answer is universally correct — sometimes confirming existence is fine, sometimes it's a meaningful leak — but whichever you choose, your tests need to assert it *consistently*, because an attacker who can distinguish "404 for real objects I can't see" from "404 for objects that truly don't exist" via some other signal (response timing, a slightly different error body) has found a leak your explicit choice was supposed to close.

And the seam itself belongs in this suite too — Part 8's consistency test, that capabilities and enforcement can never disagree, isn't a separate concern from authorization testing; it *is* authorization testing, just aimed at the boundary between two subsystems instead of one. You know you've reached this rung when the majority of your authorization tests are assertions about what gets *refused*, and a brand-new unguarded endpoint turns your build red before it ever reaches a pentest or, worse, a bug bounty report.

**Worked example.** A minimal but real authorization matrix for a `Ticket` resource:
```js
describe('authorization matrix: GET /tickets/:id', () => {
  const cases = [
    { as: 'owner',          expect: 200 },
    { as: 'orgPeer',        expect: 200 }, // same org, shared team
    { as: 'orgPeerOtherTeam', expect: 404 }, // same org, wrong team scope
    { as: 'admin',          expect: 200 },
    { as: 'otherOrgUser',   expect: 404 }, // different org entirely
    { as: 'anonymous',      expect: 401 },
  ];

  for (const { as, expect: expected } of cases) {
    it(`${as} gets ${expected}`, async () => {
      const res = await request(app).get(`/tickets/${seededTicket.id}`).set(authHeaderFor(as));
      expect(res.status).toBe(expected);
    });
  }
});
```
Notice four of the six cases assert a *denial*, and those four are exactly the ones a happy-path-only test suite would never think to write, because they don't correspond to any feature anyone requested — they correspond to a boundary nobody wanted to cross but everyone needs held.

**Self-quiz.**
1. Why does authorization resist being tested the same way features are tested — what's structurally different about the "happy path always passes" property?
2. What does it mean to make deny-by-default "executable," and how is that different from documenting it as a team convention?
3. Explain the 403-vs-404 tradeoff in your own words: what does each response leak or hide, and why must the choice be applied consistently rather than left to whichever engineer wrote a given route?

---

## Part 10 — The Authorization Seam

**Handle: One policy, three consumers, zero drift — the seam is an invariant you can draw on one page and defend to an auditor.**

Zoom all the way out. Every rung before this one was a piece; this rung is the assembled architecture. The master design is a single **policy layer** — the `can()` function from Part 3, now understood as the undisputed source of truth for the entire application — deliberately consumed by three distinct collaborators that each need a different *shape* of answer from the exact same underlying decision. The **query layer** (Part 4) consumes it as a filter, so that unauthorized rows are never fetched in the first place. The **enforcement layer** consumes it as a gate, so that unauthorized mutations are refused. The **capability layer** (Part 7) consumes it as a set of pre-computed answers, so the client can render truthfully without ever re-deriving a rule. All three read the *same* decisions — provably unable to disagree, per Part 8 — sitting on top of deny-by-default as the floor (Part 2), and the whole assembly tested adversarially, per Part 9, rather than trusted on faith.

The first real judgment call at this altitude is *where the seam physically lives* in a given stack, because the mechanism genuinely differs by architecture, and choosing correctly is the difference between a design that fits naturally and one that fights the framework forever. In a monolith, it's usually a scoped repository layer or an ORM-level policy hook — the pattern Part 4 walked through directly. In GraphQL, the natural home is field- and object-level resolver authorization, since GraphQL's execution model already resolves one field/object at a time, which maps unusually well onto per-resource policy calls. In an architecture with a browser client that should never hold a raw database-adjacent token, the seam often lives in a BFF (backend-for-frontend) that holds real credentials and re-derives capabilities for a token-free browser — a pattern that leans on identity concepts from the companion web-auth material, since this course assumes the "who is this caller" question is already answered and picks up at "what may they do." Across services, it might be a shared policy module imported everywhere, or a policy-as-code sidecar (something like OPA) that every service calls over a fast local interface. Each of these places the query/enforcement/capability trio slightly differently — and the master-level skill is choosing by the actual shape of your architecture, not by habit or by whatever the last codebase you worked in happened to do.

Three concerns separate a design that merely works in a demo from one that survives contact with production traffic and a real audit. **Performance:** attaching per-resource capabilities to a list of a hundred rows is an N+1 permission-evaluation trap waiting to happen if you call `can()` naively per row per action — the fix is batching the underlying decision, resolving relationships in bulk before evaluating, and caching decisions *within* a single request (never across requests in a way that could serve a stale "allow" to a caller whose access just changed — know precisely when a decision is safely cacheable and when staleness would itself be a breach). **Auditability and explainability:** every consequential decision should be reconstructable after the fact — "denied because the object's org didn't match the caller's org" — with grants and revokes logged and access genuinely reviewable, designed into the policy layer from the start rather than bolted on once compliance asks for it, which is always more expensive and always less complete. **Composition with the neighboring layers:** this seam consumes an already-authenticated *subject* from the identity/authentication layer (who is this, established before authorization ever runs) and a permission *model* — RBAC, ABAC, ReBAC, whatever your organization has chosen — from the models-focused authorization material this course sits above; the master-level engineer can point to exactly where each neighboring concern plugs in, rather than treating "authorization" as one undifferentiated blob.

The actual deliverable at this altitude isn't a clever check or a clever library choice — it's a one-page design of the seam that another engineer, or an auditor, could read cold and trust: what the policy source of truth is, its three consumers and how each one calls it, where physically in the stack it lives and why that placement fits this architecture, how drift between the consumers is prevented and proven (not just designed to be prevented), and how the whole thing performs and audits under real load and real scrutiny.

**Worked example.** A one-page seam description for a multi-tenant project-management SaaS, roughly the artifact this rung asks you to be able to produce:

> **Policy source of truth:** `can(subject, action, resource)` in `/policy/`, pure function, no I/O, unit-tested directly (Part 3, Part 9).
> **Query consumer:** Repository layer (`/repositories/`) takes `callerScope` (derived server-side from session: `userId`, `orgId`, `role`) as a mandatory argument on every scoped finder; `WHERE org_id = :orgId AND (owner_id = :userId OR :userId = ANY(shared_with))` (Part 4, Part 6).
> **Enforcement consumer:** Every mutating route calls `can()` directly before touching the repository's write path; deny-by-default middleware wraps all routes with no explicit policy binding (Part 2, Part 5).
> **Capability consumer:** `/me/capabilities` for global chrome; `capabilities` block attached to every resource response, computed via the same `can()` (Part 7).
> **Drift prevention:** CI consistency suite runs the full subject×resource×action matrix against both the capability endpoint and the real mutation route, asserting agreement on every cell (Part 8, Part 9).
> **Placement rationale:** Monolithic Rails-style app, single database — repository-layer scoping is the natural fit; no BFF needed since the client never holds a raw DB-adjacent token.
> **Performance:** Capability blocks on list endpoints batch-resolve org/ownership relationships before evaluating `can()`, avoiding N+1 lookups; decisions cached per-request only.
> **Audit:** Every `can()` deny logs subject, action, resource ID, and the specific scope term that failed, to a structured audit log reviewed monthly.

That's the whole architecture, legible in eight lines, each one traceable to a specific rung of this course.

**Self-quiz.**
1. Why do the query layer, the enforcement layer, and the capability layer need three different *shapes* of answer from the policy function, rather than all three just calling the same boolean-returning `can()` in the same way?
2. Give two different architectures (e.g., monolith vs. GraphQL vs. BFF-fronted browser client) and explain why the seam would physically live in a different place in each.
3. Why is "designed in from the start" meaningfully better than "bolted on later" specifically for the auditability concern, rather than just generally being good software advice?

---

## Closing the loop

Ten rungs, one argument: an authorization system is not "the rules" — it's the discipline that keeps every consumer of the rules reading from the same source. Part 1 named the risk (two places, one question). Parts 2 through 6 built the server side properly (fail closed, one policy, checked at the query, IDOR closed by construction, scopes composed correctly). Part 7 extended that same discipline to the client without ever letting the client compute a rule itself. Part 8 turned "the two sides agree" from a hope into a tested invariant. Part 9 gave you the adversarial testing habit that makes all of it trustworthy rather than merely well-intentioned. Part 10 zoomed out to the whole thing as an architecture you could draw and defend.

If you can now look at any permission-gated feature and immediately name where its policy lives, whether the query is scoped or fetch-then-filtered, whether the client re-derives the rule or reads a capability, and whether a test would catch it if those two ever disagreed — you have the whole ladder, standalone.
