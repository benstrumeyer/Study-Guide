# Deny by Default
> The server is the only real wall, the UI is just a hint, and the wall must deny unless something explicitly grants access.

**Tier:** 2/10 - Deny by Default | **Lesson handle:** `deny-by-default`

## Intuition

Picture two kinds of locks. An "allow-list" lock ships open — anyone can walk through until someone remembers to install a bolt. A "deny by default" lock ships welded shut — nobody gets through until someone explicitly cuts a door for them.

Most authorization bugs are the first kind of lock installed by people who meant to build the second. A route handler gets written, it works, it ships. Nobody wrote the "and reject everyone else" branch because in testing there was only ever one kind of user — the developer, who has access to everything. The absence of a check reads as "fine" until a request arrives that the check was supposed to catch, and by then it's a CVE, not a code review comment.

Deny by default flips the default failure mode. Instead of "any request succeeds unless something stops it," the rule becomes "no request succeeds unless something explicitly allows it." When you forget to write a check — and you will, on some route, on some Friday — a default-deny system politely 403s a legitimate user. A default-allow system silently leaks somebody else's data. One of those failures gets a support ticket. The other gets a breach disclosure.

This lesson is about installing the welded-shut lock everywhere a request enters your system, and treating anything in the UI that looks like a permission check as decoration, not enforcement.

## What's actually happening

There are really two separate claims bundled into "deny by default," and it's worth pulling them apart because they fail in different ways.

**Claim one: the UI cannot be the wall.** Anything that runs in a browser or a mobile app runs on hardware the user controls. They can read your JavaScript, they can call your API directly with curl, they can flip a hidden feature flag, they can replay a request with a different ID in the URL. A "Delete" button that's merely hidden with CSS for non-admins isn't a security control — it's a UX nicety. The actual decision about whether the delete is allowed has to be re-made on the server, on every single request, using information the server trusts (the authenticated session, not a client-supplied role field). If your mental model is "the UI enforces access and the server just does what it's told," you don't have an authorization system — you have a suggestion system.

**Claim two: on the server, the default outcome of "no matching rule" must be reject, not allow.** This is a statement about how you structure the code, not just where the code runs. Two implementations can both run entirely server-side and still differ enormously in safety:

```
// Allow-list-of-denials (fails open)
function canEdit(user, doc) {
  if (user.isBanned) return false;
  if (doc.isLocked) return false;
  return true;   // <- new roles, new resource types inherit access
}

// Deny-by-default (fails closed)
function canEdit(user, doc) {
  if (user.id === doc.ownerId) return true;
  if (user.role === "editor" && user.orgId === doc.orgId) return true;
  return false;  // <- anything not explicitly matched is rejected
}
```

The first function is a blocklist wearing an allow-list's name. Every new user type, every new resource type, every code path that forgets to set `isLocked` correctly inherits access by omission. The second function only grants access along paths someone deliberately wrote. Add a new resource type tomorrow and it's unreachable until someone adds a rule for it — annoying in a ticket, catastrophic if it had been the other way around.

This is the same shape as network firewall design (default-deny with explicit allow rules beats default-allow with explicit block rules), and for the same reason: the set of things you can enumerate and get right today is finite. The set of things that might show up tomorrow — a new endpoint, a new role, a new integration calling your API — is not. A default-deny posture makes "I forgot to handle this case" fail safe. A default-allow posture makes it fail open.

```mermaid
flowchart TD
    A[Request arrives at server] --> B{Does any rule\nexplicitly grant this?}
    B -->|Yes, matched a rule| C[Allow]
    B -->|No matching rule found| D[Deny / 403]
    B -->|Rule errored or\ncouldn't be evaluated| D
    style D fill:#4a1010,stroke:#ff6b6b,color:#fff
    style C fill:#0d3b1e,stroke:#4ade80,color:#fff
```
**The only path to "allow" is an explicit match — everything else, including errors and missing rules, resolves to deny.**

That third branch — "rule errored or couldn't be evaluated" — is the one people forget. If your permission check throws, times out, or returns `undefined` because a database lookup came back empty, what happens next? If the answer is "the request falls through to the handler," you've built default-allow with extra steps. The check has to be structured so that *any* non-affirmative outcome — false, null, undefined, exception, timeout — resolves to denial. This is why you'll often see authorization middleware wrapped in a try/catch that denies on error, rather than trusting that the happy path is the only path.

> **Common misconception:** "We check permissions in the route handler, so we're covered." Checking *somewhere* server-side is necessary but not sufficient. If the check is a scattered `if (!hasPermission) return 403` sprinkled at the top of some handlers and forgotten on others — especially ones added later, or ones reached through a less obvious path like a bulk-export endpoint or a webhook replay — you have partial coverage, which from an attacker's perspective is the same as no coverage. Deny by default means the *absence* of a check is itself a denial, not that a check exists somewhere in the codebase. We'll formalize "one policy everyone calls" in Lesson 3; this lesson is about making sure that whatever calls it fails closed.

There's a second, subtler place default-allow sneaks in: through *inheritance and inference* rather than an explicit bug. A role hierarchy where "admin implies editor implies viewer" is fine as an explicit design — but if a new permission is added to "editor" without anyone deciding whether "admin" should also get it, you're relying on the hierarchy to correctly propagate a decision nobody actually made. Deny by default extends to this: new capabilities should require an explicit decision about who has them, not silently ride along on an existing role because the code happened to be structured that way.

## The workflow (copy this)

A repeatable way to apply deny-by-default when you're building or auditing a route:

1. **Identify every entry point**, not just the ones with a visible UI button. Routes, webhooks, background jobs triggered by user input, GraphQL resolvers, admin CLI commands that take a user-supplied ID, bulk/export endpoints. Anything an external caller can reach.
2. **For each entry point, ask: what does the server know about the caller?** Not what the client claims (a `role` field in a request body is a claim, not a fact) — what the server independently verified: the authenticated user ID from a validated session/token, and whatever you look up about that ID in your own store.
3. **Write the check as a positive match, not a negative filter.** Enumerate the conditions under which access is granted. If none of them match, the function returns deny — don't write a function whose default return value is `true` or `allow`.
4. **Make "couldn't determine" equal "deny."** Wrap the check so that exceptions, missing data, and timeouts resolve to denial, not to falling through to the handler. If a permission lookup fails, that is not the same as a permission granted, and your code should not treat it that way.
5. **Verify the UI hint and the server wall independently.** Hide the button, sure — but then, without touching the UI, call the endpoint directly (curl, Postman, browser devtools network tab replaying with a different ID) as a user who shouldn't have access, and confirm the server itself rejects it. If it doesn't, the UI was your only lock.
6. **Add the negative test before you ship.** A test that asserts "user B cannot read user A's resource" is worth more than five tests asserting the happy path works — the happy path is what everyone tests anyway. (Full adversarial testing is Lesson 9; for this lesson, at minimum write the one negative case for whatever you just built.)

## Produce the artifact

Take one real route or resolver in your codebase that currently has *no* authorization check, or one you suspect is UI-only. Produce two things:

**1. A one-paragraph "trust boundary" note** naming: what the server currently trusts as the caller's identity (session? JWT claim? nothing?), and what — if anything — currently stops a request for someone else's data from succeeding.

**2. A default-deny guard function** for that route, following the shape in this lesson: explicit allow conditions, implicit deny, and a wrapper that treats any exception or missing lookup as deny. Something like:

```
function authorize(action, subject, ctx) {
  try {
    if (rule1(action, subject, ctx)) return { allowed: true };
    if (rule2(action, subject, ctx)) return { allowed: true };
    return { allowed: false, reason: "no matching rule" };
  } catch (err) {
    log.warn("authz check failed, denying", { action, err });
    return { allowed: false, reason: "check errored" };
  }
}
```

Then write the one negative test described in step 6 above and confirm it fails against the *old* code (proving the gap existed) and passes against the new guard.

## Pitfalls

- **Treating a hidden UI element as a control.** `disabled={!isAdmin}` on a button is UX. It communicates nothing to the server. Assume every button click can be replayed as a raw request with the disabled state stripped off.
- **Default parameters that quietly mean "allow."** A function signature like `checkAccess(user, resource, requireAuth = false)` bakes an allow-by-default assumption into the API itself — any caller who forgets the third argument gets an open door. Prefer signatures where omission can't accidentally mean permissive.
- **Trusting client-supplied role or org fields.** If a request body includes `"role": "admin"` and your handler reads that instead of looking up the authenticated user's actual role server-side, you've let the client assign its own permissions. The server must derive identity and role from something it verified (session, validated token), never from arbitrary request payload fields.
- **Catch blocks that swallow errors and continue.** `try { checkPermission() } catch (e) { /* ignore */ }` followed by code that proceeds as if the check passed is a fail-open bug hiding as error handling. If the check can't run, the request can't proceed.
- **New features inheriting access through an unrelated code path.** A new "export all records" endpoint that reuses an existing data-fetch function which itself has no scoping — because the original endpoint enforced scoping *earlier in the pipeline*, at the route, not in the function that actually touches the database. This is why Lesson 4 pushes the check down to the query layer: a check that lives too far from the data is easy to bypass by taking a different path to the same data.
- **Assuming "not linked in the UI" means "not reachable."** Old admin endpoints, debug routes, and internal tools that were never removed are reachable by anyone who guesses or finds the URL, regardless of whether your current UI links to them.
- **Conflating authentication with authorization.** Confirming *who* someone is (login succeeded) is not the same as confirming *what* they're allowed to do. A default-deny posture on the "what" question is required even for fully authenticated, legitimate users — logging in doesn't grant blanket access, it just tells you whose access to look up.

## Terms used

- **Fail closed / fail open** — When a check cannot complete (error, timeout, missing data), "fail closed" means the system denies the action; "fail open" means it allows it. Security-sensitive checks should always fail closed.
- **Default-deny / default-allow** — The posture a system takes toward requests that don't match any explicit rule. Default-deny rejects them; default-allow permits them. This lesson argues every authorization boundary should default-deny.
- **Trust boundary** — The line in your system across which data changes from "attacker-controlled" to "server-verified." A client-supplied `role` field is on the untrusted side of that line; a role looked up server-side from an authenticated user ID is on the trusted side.
- **Enforcement point** — The specific place in code where an allow/deny decision is actually acted on (as opposed to just computed or displayed). A UI element that's disabled is not an enforcement point; a server check that returns 403 is.
- **IDOR (Insecure/Broken Object-Level Authorization)** — Covered in depth in Lesson 5, but relevant here: it's the class of bug that results directly from default-allow — a request for `resource/1234` succeeds regardless of who's asking, because nothing explicitly checked ownership.

## Going deeper

- The OWASP Top 10's "Broken Access Control" category and the API Security Top 10's "Broken Object Level Authorization" entry are both, structurally, catalogs of default-allow failures — worth reading once you've internalized this lesson, to see the same pattern recur across dozens of real incidents.
- The network security ancestor of this idea is firewall default-deny policy: block all traffic, then explicitly permit known-good ports/hosts, rather than allow all traffic and explicitly block known-bad ones. The reasoning transfers almost word for word to application authorization.
- Lesson 3 ("One Policy, One Source of Truth") builds directly on this: once every check fails closed, the next problem is making sure there's exactly *one* place that check logic lives, so the UI and server can't drift apart on what "explicitly granted" even means.

## Check yourself

<details>
<summary>1. A junior engineer says: "We're fine, the delete button only shows up for admins in the UI." What's wrong with resting on that alone?</summary>
Nothing about the UI can stop a request from reaching the server — a user can call the delete endpoint directly with any HTTP client, bypassing the button entirely. The UI hiding the button is a UX nicety, not an enforcement point. The server must independently verify, on every request, that the authenticated caller is allowed to perform the delete, using server-verified identity/role data, not anything the client claims.
</details>

<details>
<summary>2. Two authorization functions both run entirely on the server. One returns `true` unless a rule matches (an explicit blocklist). The other returns `false` unless a rule matches (an explicit allowlist). Why does location alone not make either one safe?</summary>
Running on the server only satisfies "the client can't bypass this by editing local code" — it says nothing about what happens when no rule matches. The blocklist-shaped function silently grants access to any case its author didn't anticipate (new roles, new resource types, edge cases) — it fails open. The allowlist-shaped function rejects anything not explicitly reasoned about — it fails closed. Deny by default requires the second shape specifically, not just server-side placement.
</details>

<details>
<summary>3. A permission-check function throws an exception because a database lookup for the user's org membership times out. What should happen to the request, and why?</summary>
The request should be denied. A failed or incomplete check is not evidence of permission — it's an unknown, and an unknown must resolve to deny, not to falling through and letting the handler proceed as if the check had passed. This usually requires explicitly wrapping the check in error handling that denies on any exception, rather than trusting the "happy path" is the only path execution can take.
</details>

<details>
<summary>4. Why is a client-supplied `"role": "admin"` field in a request body dangerous even if the server checks it before allowing an action?</summary>
Because the client fully controls what's in its own request body — a caller can set that field to anything, regardless of their actual assigned role. Checking it still runs server-side code, but the data being checked crossed the trust boundary from an untrusted source. The server must derive role/identity from something it independently verified — a validated session or token, looked up against its own store — not from arbitrary fields in the incoming payload.
</details>

<details>
<summary>5. A new "bulk export" endpoint reuses an existing data-fetch function that has no built-in scoping, because the *original* caller of that function enforced scoping earlier, at its own route. What failure mode does this illustrate, and which later lesson addresses the fix?</summary>
This illustrates access being inherited through an unrelated path rather than explicitly re-verified — the new endpoint silently gets unscoped access because the check lived too far from the actual data access. It's still "deny by default" in spirit but implemented in a way that's easy to bypass by routing around the one place the check happened to be written. Lesson 4 ("Check at the Query Layer") addresses this directly by pushing the check down into the data-access layer itself, so any caller of that function — old or new — gets the scoping automatically.
</details>

## TL;DR

- The UI is a hint, not a wall. Anything a client can see or run, a client can also route around — the server is the only enforcement point that counts.
- On the server, structure checks as explicit allow-lists: enumerate what grants access, and let anything unmatched fall through to deny.
- Never let "the check didn't run" or "the check errored" be equivalent to "the check passed." Fail closed, always.
- Never trust client-supplied identity or role fields in a request payload — derive them server-side from a verified session or token.
- New endpoints, roles, and resource types don't inherit safe defaults automatically — each one needs an explicit decision, or it should be unreachable until someone makes one.
- Test the negative case directly: as a user who shouldn't have access, hit the raw endpoint (not the UI) and confirm you get denied.
- A check that lives at the route but not at the data-access layer is bypassable by any new code path that reaches the same data a different way (see Lesson 4).
- Default-deny is the same principle as firewall policy: block everything, explicitly permit the known-good — not the reverse.
