Permissions In Practice. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/high-level-lesson.md)
5. [The Two Place Problem](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/lessons/L01-the-two-place-problem.md)
6. [Deny By Default](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/lessons/L02-deny-by-default.md)
7. [One Policy Source Of Truth](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/lessons/L03-one-policy-source-of-truth.md)
8. [Check At The Query Layer](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/lessons/L04-check-at-the-query-layer.md)
9. [Idor Broken Object Authorization](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/lessons/L05-idor-broken-object-authorization.md)
10. [Composing Scopes](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/lessons/L06-composing-scopes.md)
11. [Capability Endpoints](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/lessons/L07-capability-endpoints.md)
12. [Killing Policy Drift](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/lessons/L08-killing-policy-drift.md)
13. [Testing Authorization](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/lessons/L09-testing-authorization.md)
14. [The Authorization Seam](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/lessons/L10-the-authorization-seam.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/permissions-in-practice/dictionary.md)


Part 1. Index.

Permissions in Practice.
The fullstack authorization SEAM (above the models focused authorization guide).

A 10 rung ladder from beginner to mastery.
Rate yourself
The route up (concepts)
Dictionary
High level lesson (mobile mini course)

Lessons.


Part 2. Rubric.

Permissions in Practice, The Full Stack Authorization Seam: 1, 10 Self Assessment Rubric.

Most teams already know what authorization is, roles, permissions, tenants, ownership. Where systems actually break is the seam: the join between the server that enforces permission and the client that renders it, and the join between the route that receives a request and the query that returns the rows. A permission answered in two places drifts into two answers, a button that 403s, or worse, an action the UI hid but the server happily performed. This rubric measures whether you can make one server side policy the single source of truth for three consumers at once, the data layer that filters, the enforcement layer that allows, and the capability layer that tells the client what to show, and prove they can never disagree. Score yourself on what you can wire, scope, and test under an attacker sending raw requests, not on models you can name. This guide sits above the models focused Authorization ladder and beside Web Auth & Identity; it assumes you already know who the user is and which model you're using, and teaches where the check lives and how the two ends stay in sync.


Part 3. Concepts.

Permissions in Practice, The Full Stack Authorization Seam: The Route Up.

You already know the models, roles, attributes, ownership, tenants. This ladder is about the part that actually breaks in production: the seam. Authorization has to be answered in more than one place, the server that allows an action and the client that shows it; the route that receives the request and the query that returns the rows, and the instant those places compute the answer independently, they drift into two answers. The result is either a button that hides a feature the server would have allowed, or, far worse, a request the UI hid but the server happily performed. This guide climbs from naming that two place problem, through the discipline of one server side policy called from everywhere, down into the query layer where object level bugs are killed by construction, out to the capability endpoints that let the client render from the server's own answer, and up to proving the two ends can never disagree, testing it adversarially, and designing the whole seam as an architectural invariant. It sits above the Authorization models ladder (which teaches RBAC / ABAC / ReBAC / policy as code) and beside Web Auth & Identity (which teaches how you know who the caller is). Assume both of those; this is where the check lives and how the ends stay in sync. Each rung leans on the one below it. Build the handle before you climb.
Beginner The Two Place Problem.

Cluster: Every app answers "what may this user do?" in two places, the UI and the server, and they must come from one rule.

Open any authenticated app and there are always at least two answers to the same permission question. The frontend answers it to decide whether to render the "Delete" button, enable the "Approve" menu item, or route the user away from the admin page. The server answers it again, or is supposed to, when actually arrives. These are the same question, "may this user do this?", asked by two different layers, and the entire discipline of full stack authorization is the practice of making sure both answers come from one underlying rule. When they diverge, exactly two things go wrong, in opposite directions. If the UI is stricter than the server, you get a usability bug and a confused, over restricted user (and a false sense that the feature is protected). If the UI is looser than the server, it shows an action the server would refuse, best case is an ugly error when the button 403s; but the mirror failure is the dangerous one: the UI hides an action, the team assumes it's therefore unavailable, and no server check is ever written, so anyone who sends the raw request succeeds.

The reframing that starts this whole ladder is to stop seeing "frontend permissions" and "backend permissions" as two features and start seeing them as two consumers of one decision. The button's visibility and the endpoint's allow/deny are two faces of the same coin, and your job across the next nine rungs is to mint that coin once, on the server, and hand the same face to both. Before you can do that, you have to be able to see the seam: to look at a feature and point precisely at where the client decides to show it and where (or whether) the server decides to allow it.

Handle: The button and the endpoint are two faces of one coin, mint it once.

Lesson: L01, The Two Place Problem
Beginner Deny by Default.

Cluster: The server is the only wall; the UI is a hint; and the wall denies unless something explicitly allows.

An attacker never uses your interface. They send raw HTTP with a script, so every control you enforce only in the browser, a hidden button, a disabled field, a guarded route, is a usability nicety and protects nothing. The server is the single place a "no" can be made real, because it is the only layer that can independently re derive who the caller is (from a trusted session or token, never from a value the client sent about itself) and what they may do (from state it trusts). This much you carry over from web auth and the authorization models guide. The new emphasis at the seam is posture: deny by default. The safe design makes "no policy found" mean "denied," so that an endpoint someone adds next quarter, and forgets to wire a check into, fails closed, it refuses everyone, rather than failing open and exposing itself to everyone. Deny by default turns the most common authorization failure (a forgotten check) from a silent breach into a visible, testable outage.

This principle has a precise operational tell: does your code fail closed or fail open? A guard that allows the action when the permission lookup returns nothing, throws, or times out is failing open, one flaky dependency and everyone is an admin. A guard that denies on absence, error, or ambiguity is failing closed. The same idea scales up to the whole system: the default answer to "is this allowed?" for any subject action resource triple you have not explicitly granted is no. Least privilege is the same rule stated as a goal, grant the minimum, and deny by default is how you make the code enforce it even when a human forgets.

Handle: No rule means no, the wall refuses everyone the policy didn't explicitly let in.

Lesson: L02, Deny by Default
Novice One Policy, One Source of Truth.

Cluster: Pull every permission decision into one server side function that both enforcement and UI call.

The two place problem is only solvable if the two places call the same code. That means refusing to scatter and inline across routes, service methods, and React components, and instead centralizing every decision behind one server side policy surface, conventionally a single function, (some stacks call it a policy object, an ability, or a guard). This function is the source of truth. The enforcement path calls it before mutating. The capability path (rung 7) calls it to tell the client what to render. A background job calls it before acting on a user's behalf. Because there is exactly one implementation of "may Alice publish this article?", there is exactly one answer, and the seam cannot drift by construction, every consumer reads the same coin.

Centralizing also makes the policy legible and testable as a unit, which is what makes rungs 8 and 9 possible: you can read the whole authorization surface in one module instead of grepping a hundred call sites, review a policy change as a diff, and unit test the decision function directly with no HTTP in the way. The discipline is not about a specific library, Pundit, CASL, Oso, a hand rolled module, or a policy as code engine all serve, it's about the shape: decisions computed in one place, enforcement and rendering reduced to "gather the inputs, ask can, obey the answer." Keep the function pure and dependent only on trusted inputs (the authenticated subject, the loaded resource, the action) and everything above it composes cleanly.

Handle: One can to rule them all, every layer asks the same oracle, so every layer gets the same answer.

Lesson: L03, One Policy, One Source of Truth
Novice Check at the Query Layer.

Cluster: Push authorization down from the route into the data access, so the query returns only rows the caller may see.

A route level check, a middleware guard that asks "is this caller an editor?", answers the action type question and nothing more. It cannot answer "may this caller read this order," because at the route the object hasn't been loaded yet and the check has no idea whose order number 123 is. So the classic broken shape is: authenticate the user, confirm the role, fetch straight from the URL, return it, and hand back a stranger's data. The structural fix is to move the authorization down to where the data is accessed and scope the query itself: instead of "fetch order 123, then hope to check it," you write "fetch order 123 that belongs to this caller's org and is owned or shared to this caller." If the row doesn't match the scope, the query returns nothing, and there is no unauthorized object to leak because one was never loaded. Authorization stops being an if you might forget after the fetch and becomes a WHERE clause the fetch cannot happen without.

This is the highest leverage structural move in the guide. A scoped data access layer, a repository, query builder, or ORM scope that injects the caller's org and ownership constraints automatically, makes the default fetch safe, so that a new engineer who has never heard of your tenancy model still can't write an unscoped read, because the only findOrder available is the scoped one. It also composes upward: list endpoints get filtering for free (you return the rows the scope allows, not "all rows minus a post filter"), and single object endpoints get their ownership check as a side effect of loading. The route check for coarse action type still has its place; the point is that object level authorization belongs at the query, not the router.

Handle: Authorization is a WHERE clause, not an afterthought, scope the query and the unauthorized row never loads.

Lesson: L04, Check at the Query Layer
Intermediate IDOR & Broken Object Level Authorization.

Cluster: The single most common real world authz bug, and how query layer scoping kills it by construction.

Insecure Direct Object Reference (IDOR), the same failure the API security world now calls Broken Object Level Authorization (BOLA), and consistently the number 1 entry on the OWASP API Security Top 10, is what rung 4 exists to prevent, and it deserves its own rung because it is everywhere and it looks correct. The shape: an endpoint authenticates the user, confirms they hold the right role, reads an identifier straight from the request (, an ID in the JSON body), fetches that object, and returns or mutates it, never verifying the caller's relationship to that specific object. The role check passes, the code reads as complete, the demo works because the developer only ever looks at their own data, and the bug ships. Attackers find it in minutes by incrementing an ID. Unguessable UUIDs raise the guessing cost but enforce nothing, IDs leak through logs, referrer headers, shared links, and the client itself, so "hard to guess" is never "authorized."

The reason this rung sits directly on rung 4 is that query layer scoping is the structural cure: if every fetch is scoped to the caller's org and ownership, for someone else's order returns nothing, and IDOR is impossible by construction rather than by a check you remembered. But there is a companion failure to know by name: Broken Function Level Authorization (BFLA), where the object check is fine but a privileged action (an admin only route, a bulk operation) is exposed without an action level check, often a new endpoint no one wired a guard into, which is exactly why deny by default (rung 2) matters. The practical skill is the audit: enumerate every "by ID" and every state changing endpoint, and for each, name the ownership/relationship check and the action check that must hold, then find the one relying on the role check alone and close it.

Handle: If you can read your neighbor's record by changing a number in the URL, the role check lied, ownership lives at the query.

Lesson: L05, IDOR & Broken Object Level Authorization
Intermediate Composing Scopes: Role, Org, Resource.

Cluster: A real decision is the AND of independent scopes, role scoped, org scoped, resource scoped, each from trusted state.

Real authorization decisions are rarely one check; they are the composition of several independent scopes that must all hold. Role scoped: does the caller's role permit this action type at all? Org/tenant scoped: does the target object live inside the caller's organization, so that even a legitimate admin of Org A can't touch Org B? Resource scoped: does the caller own this specific object, or hold a grant/share/membership on it? The decision is the logical AND of these, deny if any scope fails, and the discipline is that each scope is derived only from trusted server state: the org from the authenticated session, ownership from the loaded row, the role from your policy store, never from a tenantId or ownerId the client supplied about itself (trusting a client supplied tenant ID is a one line cross tenant breach). This is the concrete, code level version of the composition that the models guide covers abstractly: here you're wiring role + tenant + ownership into one predicate and one scoped query.

The scopes interact in ways that matter. Org scope and resource scope are not redundant: ownership without a tenant filter still leaks across tenants if two orgs can somehow reference the same object space, and a tenant filter without ownership lets any member of your org read every colleague's private records. They also compose with the query layer (rung 4), the cleanest implementation applies org scope and ownership as query constraints and reserves role checks for the coarse action gate, and they set up the capability layer (rung 7), because "what may I do to this object?" is answered by evaluating the same composed predicate. When you can look at a rule like "a team lead may reassign a ticket only within their own team and only if the ticket isn't locked" and decompose it into role ∧ org ∧ resource ∧ state, each sourced from trusted data, you have the intermediate skill this rung certifies.

Handle: Role ∧ org ∧ resource, every term from trusted state, one AND that's false denies the whole request.

Lesson: L06, Composing Scopes: Role, Org, Resource
Advanced Capability Endpoints.

Cluster: Serve the client the server's own permission answers so the frontend renders from them instead of re deriving the rules.

Now cross to the other side of the seam. The client genuinely needs to know what the user may do, to show or hide the "Delete" button, gray out "Approve," reveal the admin nav, and the wrong way to give it that is to reimplement the policy in JavaScript, which instantly creates a second source of truth that drifts from the server's. The right way is a capability endpoint: the server evaluates its own policy and hands the client the answers. Two common shapes. A coarse, per user map: returns something like for global/action type abilities, fetched once and used to gate navigation and top level buttons. And per resource capabilities: each object in a response carries its own permission block, computed by the same can the enforcement path uses, so the row's action buttons render from the server's verdict on that row. The frontend's job collapses to "read the flag, render accordingly," carrying zero policy logic.

The engineering care here is real. Capabilities must be computed by the same policy function as enforcement (rung 3), if you fork the logic to "make the capability response convenient," you have rebuilt the drift you're trying to kill. You have to avoid an N+1 permission explosion when attaching permissions to a list of a hundred rows: batch the decision, resolve relationships in bulk, and cache within the request. And you must hold the security line, capabilities are a rendering hint for a cooperating client, never the enforcement; the server still checks on every mutation, because an attacker will call the mutation endpoint directly regardless of what the capability map said. Done well, capability endpoints are what let a rich UI stay perfectly in step with server policy while writing none of it.

Handle: Don't reimplement the rules in the client, ship the answers; the frontend reads flags, the server keeps the truth.

Lesson: L07, Capability Endpoints
Advanced Killing Policy Drift.

Cluster: Prove the enforcement path and the capability path can never disagree, because both consume one policy, and test that invariant.

The seam's defining risk now has a name: policy drift, the enforcement answer and the capability answer diverging until the UI promises something the server refuses, or hides something the server allows. Rungs 3 and 7 make drift structurally hard by routing both paths through one can, but "hard" is not "proven," and drift creeps back in through convenient shortcuts: a capability response hand computed for one screen, an enforcement check that adds a condition the capability forgot, a new action shown by the client but guarded by a subtly different predicate on the server. The advanced skill is to treat consistency between the two ends as an explicit invariant you assert: for every action on every resource, if the capability response says allow, the corresponding mutation endpoint must allow the identical request, and if it says deny, the endpoint must 403. When those two are wired to the same predicate this is true by construction; the test exists to catch the moment someone re forks the logic.

Concretely, this means designing the enforcement point and the capability point to reference the same action identifiers and the same policy function, so the mapping is mechanical, and then writing a consistency test that, for a matrix of subjects and resources, asks the capability endpoint and then fires the real mutation and asserts they agree. This is also where you enforce the "capabilities are hints, not enforcement" contract from the other direction: the test proves the server would have denied even though the capability said deny, i.e., that hiding the button was backed by a real wall. Killing drift is the payoff of the whole guide: it's the reason to have done the centralization and the capability work, and it's what lets you change a policy in one place and trust that both the button and the endpoint moved together.

Handle: If the button says yes, the endpoint must say yes, and a test, not a hope, is what guarantees it.

Lesson: L08, Killing Policy Drift
Expert Testing Authorization.

Cluster: Authorization is invisible on the happy path, so it must be tested adversarially, negative cases, matrices, cross tenant fixtures, and a default deny CI gate.

Authorization has a cruel property: the happy path always passes. The logged in user sees their own data, the demo works, and every bug, the forgotten check, the dropped tenant filter, the mass assignable role field, lives exclusively in paths no one exercised. So authorization cannot be tested the way features are; it has to be tested adversarially, and the real assertions are the negative ones: the requests that must return 403 or 404. The core artifact is an authorization matrix, subjects (owner, peer in same org, admin, user in a different org, unauthenticated) crossed with resources and actions, where you deliberately populate and assert the cells that must be denied, because those are the ones production forgets. You back it with fixtures that make cross tenant and cross user access easy to attempt in a test (two orgs, two users, seeded objects), and you keep a permanent regression test for every IDOR you ever fixed, because the same missing scope grows back.

Two refinements distinguish the expert. First, make deny by default executable: a CI check (a route inventory that fails the build when an endpoint ships with no policy binding, or a test harness that hits every route unauthenticated and asserts none returns 200) turns "we should always add a check" from a code review hope into a gate that cannot be forgotten, the rung 2 posture as an automated guarantee. Second, know the 403 versus 404 decision: returning 403 ("forbidden") on a resource the caller may not even know exists leaks its existence; returning 404 hides it. Which you choose is a real information disclosure decision, and your tests must assert the chosen behavior consistently so an attacker can't distinguish "doesn't exist" from "exists but not yours." Test the seam too: the consistency test from rung 8 belongs in this suite. When your authorization tests are mostly assertions about what is refused, and a new unguarded endpoint turns the build red, you have this rung.

Handle: Test what's refused, not what works, and make a policy less endpoint fail the build, not the pentest.

Lesson: L09, Testing Authorization
Master The Authorization Seam.

Cluster: One policy layer as the sole source of truth for filtering, enforcement, and capabilities, designed as an architectural invariant, sized, audited, and explained.

At the top, the seam is architecture. The master design is a single policy layer that is the undisputed source of truth, deliberately consumed by three collaborators: the query layer that filters rows to what the caller may see, the enforcement layer that allows or refuses mutations, and the capability layer that tells the client what to render, all three reading the same decisions, provably unable to disagree, with deny by default as the floor and the whole thing tested adversarially. The architect's first judgment is where the seam physically lives in a given stack, because the mechanism differs: a scoped repository or ORM policy in a monolith; field and object level resolver authorization in GraphQL; a BFF that holds tokens and re derives capabilities for a browser it keeps token free (the pattern from the web auth ladder); a shared policy module or a policy as code sidecar across services. Each places the query/enforcement/capability trio differently, and choosing by the shape of your architecture, not by habit, is the master call.

The remaining concerns are the ones that separate a design that works in the demo from one that survives production. Performance: attaching per resource capabilities to large lists is an N+1 permission trap, so you batch decisions, resolve relationships in bulk, and cache decisions within a request (and know when a decision is safely cacheable across requests and when staleness would be a breach). Auditability and explainability: every consequential decision should be reconstructable ("denied because the object's org ≠ the caller's org"), grants and revokes logged, and access reviewable, designed in, not bolted on. Composition with the neighbors: this seam consumes identity from Web Auth & Identity (the trusted subject) and a policy model from Authorization (RBAC/ABAC/ReBAC), and the master can say exactly where each fits. The deliverable is not a clever check; it is a one page design of the seam, policy source of truth, its three consumers, where it lives, how drift is prevented and tested, how it performs and audits, that another engineer can read and trust as a single invariant.

Handle: One policy, three consumers, zero drift, the seam is an invariant you can draw on one page and defend to an auditor.

Lesson: L10, The Authorization Seam


Part 4. High Level Lesson.

Permissions in Practice, High Level Lesson.
The full stack authorization seam, standalone: one policy source of truth on the server driving both data layer filtering and UI capabilities, in ten parts.

This is a self contained mini course. It doesn't assume you have the other lessons in this ladder open, though it climbs the same ten rungs they do. If you already know the models of authorization, RBAC, ABAC, ownership, tenancy, this is the layer above that: not "what are the rules," but "where do the checks actually live, and how do you stop the UI and the server from disagreeing about them." Read it end to end once, then use it as something to talk through out loud, each part ends with questions you should be able to answer without looking back.

The whole course is one argument, repeated at increasing altitude: an app answers "what may this user do?" in more than one place, and unless you deliberately force those places to share one brain, they will silently disagree, and the disagreement is where real breaches live. Part 1 names that problem. Parts 2 through 6 build the server side wall properly, deny by default, one policy function, checks pushed down to the query, the IDOR bug this prevents, and how real decisions compose from several independent scopes. Part 7 crosses to the client side and shows how to give the UI truthful information without letting it re derive the rules itself. Part 8 proves the two sides can't drift. Part 9 is how you test all of this adversarially. Part 10 zooms out to the whole thing as one architectural invariant you could draw on a whiteboard and defend to an auditor.

Part 1, The Two Place Problem.

Handle: The button and the endpoint are two faces of one coin, mint it once.

Every authenticated app answers the same question twice, in two different places, at two different times, on two different machines. The UI answers it first: should this "Delete" button render, should this menu item be enabled, should this route even be navigable for this user. Then, later, when the request actually leaves the browser, the server answers the exact same question again, or is supposed to: does this user actually get to delete this thing.

These aren't two questions. They're one question, asked by two consumers. The trouble starts the moment somebody writes the answer down twice, once as UI logic, once as server logic, because now there are two rulebooks, and nothing forces them to agree tomorrow just because they agree today. Think of two bouncers at a club: one at the door checking "are you 21," one at the bar checking again before pouring a drink. If they're working from separately maintained lists, eventually one of them is wrong, and which direction it's wrong in matters enormously.

If the UI is stricter than the server, hiding something the server would actually allow, that's a usability bug. Annoying, but safe, because the server is still the wall. If the UI is looser than the server, showing a button that leads to a request the server rejects, worst case is a confusing 403 on click. But there's a third, genuinely dangerous case hiding behind that one: the UI hides an action, the team quietly starts treating "hidden in the UI" as equivalent to "blocked," and nobody ever gets around to writing the actual server side check. Now the only thing standing between an attacker and that action is whether they happen to open dev tools. They will.

That's the core reframe this whole course builds from: the UI is a hint. The server is a wall. Confusing which is which is the seed of nearly every authorization bug you'll ever chase down. The UI runs on hardware the user controls, a browser tab, a phone's memory, so anything it decides can be inspected, edited, or bypassed with nothing fancier than opening dev tools or firing a raw HTTP request. The server runs on hardware you control, so it's the only place a "no" can be made real, but only if it actually re derives the answer independently, every time, rather than trusting anything the client claims about itself.

There's a subtler version of this same problem worth flagging early, because you'll meet it again by name in Part 4: even within "the server," there can be more than one place a check needs to happen. A route level guard that says "is this user an admin" answers a different, coarser question than "can this specific user see this specific row." Passing the first doesn't guarantee the second holds. For now, just notice that the seam isn't strictly "frontend versus backend", it's "any two independent implementations of the same rule," and that can happen entirely inside your backend if you have both a REST API and a GraphQL API, or a web backend and a separate mobile backend, each hand rolling its own copy of "can this user edit this document."

Worked example. A SaaS app has an "Approve Invoice" button, shown only to users with the finance role. Click it, and the browser fires. Trace that one click end to end: the React component checks before rendering the button, that's rule copy number 1, living in a file. The request goes out. On the server, the Express route handler for checks again, rule copy number 2, living in a route file. Today, these two checks happen to agree, because they were written in the same sprint by the same engineer. Eighteen months from now, a new "controller" role gets added that should also approve invoices under $500. The engineer updates the UI dropdown visibility logic (so controllers see the button) but the ticket doesn't mention the server route, and nobody re reads that file. The button now appears for controllers. The server still 403s them, the safe failure. Six months after that, a different engineer, debugging a complaint that "controllers can't approve invoices even though the button is right there," "fixes" it by loosening the server check to, with no amount limit, because the amount limit rule only ever lived in someone's head, not in either rulebook. Now controllers can approve invoices of any size. Nobody wrote a vulnerability. Two rulebooks just quietly stopped agreeing, the way they always eventually do.

Self quiz.
A "Delete" button is disabled in the UI for non admin users. Does that alone protect the delete action? Why or why not?
Why is "we'll unify the two rulebooks later" a plan that reliably fails, even when everyone involved has good intentions?
Give an example of the two place problem that has nothing to do with frontend versus backend.

Part 2, Deny by Default.

Handle: No rule means no, the wall refuses everyone the policy didn't explicitly let in.

Once you accept that the server is the only real wall, the next question is what that wall does when it doesn't know the answer. An attacker never uses your interface, they send raw HTTP from a script, so any control that exists only in the browser protects nothing against them. That much follows directly from Part 1. What Part 2 adds is a posture for the server side itself: when a permission lookup comes back empty, or errors, or times out, or simply nobody ever wrote a rule for this new endpoint, what happens?

There are exactly two possible defaults, and they are not symmetric in risk. Fail open means "if I can't determine the answer, allow it." Fail closed means "if I can't determine the answer, deny it." Fail open code looks something like or a guard clause that only blocks on an explicit deny, silently permitting everything else. It works fine every day the permission service is healthy and every rule has been written, and then one flaky dependency, one forgotten rule, one new endpoint nobody wired a check into, and it fails silently toward granting access to everyone. Fail closed code inverts that: absence of a rule, an error mid lookup, an ambiguous state, all of it resolves to "no." The failure mode becomes an outage (visible, page worthy, gets fixed fast) instead of a breach (invisible until someone finds it, possibly the hard way).

This is deny by default, and it has a precise operational tell you can check on any codebase: does a permission check that returns nothing, throws, or times out result in access being granted or refused? If granted, you have a live landmine sitting in your dependency graph, waiting for the day the permission service has a bad five minutes. Deny by default doesn't just apply to individual guard clauses, it's the same idea scaled to the whole system. For any (subject, action, resource) triple you have not explicitly granted, the answer the system gives is "no." A brand new endpoint someone ships next quarter and forgets to attach a policy check to should, by construction, refuse everyone, a loud, obvious bug that gets caught in the first QA pass, rather than quietly admitting everyone, a bug that only surfaces when someone notices unexpected data access, usually much later and usually the hard way.

Least privilege is the goal shaped version of the same idea: grant the minimum access necessary. Deny by default is how you make the code honor that goal even when a human forgets to write a rule, which they eventually will, because humans forget things and codebases grow faster than anyone's mental model of them.

Worked example. Consider two ways to write the same route guard.

Fail open (dangerous):

If policyStore.lookup throws because the policy service is down, the await rejects, and depending on how the surrounding code handles that exception, it's entirely possible the route just. proceeds, because nothing in this function's logic path explicitly denies on error. A five minute blip in a downstream service becomes a five minute window where every guarded action in the app is open to everyone.

Fail closed (correct):

Now the same outage produces 403s across the app, a bad five minutes for users, an obvious, loud, on call paging five minutes for you, instead of a silent five minute window where the wall simply wasn't there. Nobody chooses between "outage" and "no problem." They choose, whether they realize it or not, between "outage" and "breach," and only one of those is the safe failure.

Self quiz.
What's the operational test for whether a piece of authorization code fails open or fails closed?
Why is a forgotten policy check on a new endpoint more dangerous under fail open than under fail closed, even though in both cases someone forgot something?
How does "deny by default" relate to the principle of least privilege, are they the same thing?

Part 3, One Policy, One Source of Truth.

Handle: One can to rule them all, every layer asks the same oracle, so every layer gets the same answer.

Part 1 named the two place problem. Part 3 is the actual structural fix, and everything from here to the end of the course depends on it. The two place problem is only solvable if the two places call the same code, not two independently maintained implementations that happen to agree today. That means refusing to scatter and inline across route handlers, service methods, and React components, and instead centralizing every permission decision behind one server side function. Conventionally you'd call it, some stacks call it a policy object, an "ability," a guard, or route it through a policy as code engine, but the name matters less than the shape: there is exactly one place in your entire system where "may Alice publish this article?" gets computed, and every consumer of that answer calls into it rather than re deriving it.

The enforcement path calls can before mutating anything. The query layer (Part 4) calls it, or a scope it produces, to filter what rows even get returned. The capability layer (Part 7) calls it to tell the client what to render. A background job that acts on a user's behalf calls it before touching their data. Because there's exactly one implementation of the rule, there is exactly one answer, the seam cannot drift by construction, because there's no second copy of the logic left to drift from.

There's a second payoff beyond just "no drift," and it's what makes the later, more advanced rungs of this course possible at all: centralizing the policy makes it legible and testable as a unit. You can read the entire authorization surface of your application in one module instead of grepping a hundred call sites scattered across routes and components. You can review a policy change as a single focused diff instead of hunting down every place a rule might be duplicated. You can unit test the decision function directly, with no HTTP server, no browser, no database fixtures beyond what the function itself needs, just call and assert the boolean. Part 9's entire testing strategy leans on this: you cannot write a clean authorization test matrix against logic that's smeared across forty files.

None of this is about a specific library. Pundit, CASL, Oso, a hand rolled module with a big switch statement, a policy as code sidecar like OPA, any of them can serve. What matters is the shape: decisions computed in exactly one place, and every other layer of the app reduced to "gather the inputs, ask can, obey the answer, nothing more." Keep the function itself pure and dependent only on trusted inputs, the authenticated subject (from a session or token, never from something the client claims about itself), the resource (loaded from your own trusted data store), and the action being attempted. If can stays that disciplined, everything built on top of it in the rest of this course composes cleanly. If it starts reaching out to make its own untrusted assumptions, or gets forked "just this once, for one screen," the whole architecture built on top of it inherits that crack.

Worked example. Before centralizing, a codebase might have this scattered across three files:

Three independent statements of "roughly" the same rule, none identical, none calling the others, each one a separate place a future edit can introduce a mismatch (notice the route check and the service check don't even agree with each other, the route allows the author, the service doesn't check authorship at all). After centralizing:

Now there is one rule, stated once, and three call sites that each ask the same oracle. Change the rule, say, allow a role to publish anything regardless of draft status, and you change it in exactly one function, and every consumer picks it up automatically.

Self quiz.
What specific property of a scattered, "written three times" policy makes drift not just possible but effectively inevitable?
Why does centralizing the policy function make Part 9's testing strategy dramatically easier, beyond just "fewer places to look"?
What does it mean for can to stay "pure," and why does that matter for everything built on top of it?

Part 4, Check at the Query Layer.

Handle: Authorization is a WHERE clause, not an afterthought, scope the query and the unauthorized row never loads.

Now push the policy down to where it actually needs to bite. A route level check, middleware that asks "is this caller an editor?", only answers a class question: can this kind of user hit this kind of endpoint at all. It cannot answer the question that actually matters to security: "may this caller read this specific order?", because at the moment the route guard runs, the specific object hasn't even been loaded yet. The guard has no idea whose order number 123 is; it only knows the caller is an editor, and most editors are editors for some order.

This gap produces the single most common broken shape in real codebases: authenticate the user, confirm the role at the route, then straight from the URL parameter, and return whatever comes back. Every step in that sequence looks correct in isolation. The role check passes. The fetch succeeds. The response goes out. And it might be a complete stranger's order, because nothing in that chain ever asked "does order 123 belong to a scope this caller is allowed to touch."

The structural fix is to relocate the check from the route down to the data access itself, and to change its shape from an if you might remember to add, into a filter the fetch structurally cannot happen without. Instead of "fetch order 123, then hope to check ownership afterward," you write "fetch order 123 that belongs to this caller's org and is owned or shared to this caller" as one query. If the row doesn't satisfy that predicate, the query returns nothing, not a redacted object, not a 403 with a helpful message, nothing. As far as the caller can tell, the row simply doesn't exist. Authorization stops being a decision the route makes about the data after fetching it, and becomes a constraint the fetch itself always carries, a WHERE clause, not an afterthought.

This is the highest leverage structural move in the whole course, for one reason: it makes the safe path the only path. A scoped repository function, where callerScope is a required argument, not optional, means a brand new engineer who has never heard of your tenancy model, writing a script at 2am to "just check one thing," still cannot accidentally write an unscoped read, because there is no unscoped function sitting there to call. Compare that to "fetch then filter", which works fine today, but leaves the dangerous unscoped fetch sitting right there in the code, one refactor or one copy paste without the if away from becoming a live vulnerability. Query layer scoping doesn't just fix today's bug; it removes the material the next bug would have been built from.

It also composes upward for free. List endpoints get filtering automatically, you return exactly the rows the scope allows, not "all rows, then a post filter step someone has to remember to add." Single object endpoints get their ownership check as a side effect of the fetch succeeding at all, rather than as a separate step. And it feeds directly into Part 5, because query layer scoping is precisely the structural cure for the bug class that rung names.

A route level check for coarse action type still has real value, it's a cheap, early rejection for "this user can never call this endpoint type at all," and it saves you from doing scoped query work for requests that were never going to succeed. The point isn't that route checks are wrong; it's that object level authorization specifically belongs at the query, not the router, and route checks alone cannot substitute for it.

Worked example. Route level only (broken):

Any authenticated finance role user can read any invoice from any org by changing the ID in the URL. The role check passed; the object was never checked.

Query layer scoping (correct):

Now the only invoice this route can ever return is one whose orgId matches the caller's, because there is literally no code path in getInvoice that can produce anything else. Notice also the identical 404 for "doesn't exist" and "exists but isn't yours", a distinct 403 for the second case would tell an attacker the ID was valid, a small but real information leak.

Self quiz.
Why does a correctly implemented route level check still fail to prevent one caller from reading another caller's specific record?
What's the danger in the "fetch then filter" pattern (findById then an if check), even though it produces the same correct result as query layer scoping today?
Why should "row doesn't exist" and "row exists but you can't see it" produce the identical response?

Part 5, IDOR & Broken Object Level Authorization.

Handle: If you can read your neighbor's record by changing a number in the URL, the role check lied, ownership lives at the query.

Part 4 built the cure; this rung names the disease, because it deserves its own name, it is consistently the number 1 entry on the OWASP API Security Top 10, it is everywhere in production codebases, and it is uniquely dangerous because it looks correct when you read the code. IDOR, Insecure Direct Object Reference, which the API security world now more precisely calls Broken Object Level Authorization (BOLA), is what happens when an endpoint authenticates the user, confirms they hold some generically appropriate role, reads an identifier straight off the request (a URL path segment, a query parameter, an ID buried in a JSON body), fetches that specific object, and returns or mutates it, without ever verifying the caller's relationship to that particular instance.

The reason it ships so often isn't carelessness in the way a typo is carelessness, it's that the code reads as complete. There's authentication. There's a role check. There's a fetch. There's a response. Every box a code reviewer scans for is checked. The demo works, because the developer testing it only ever looks at their own data, and their own data always passes their own scope by definition. The gap is invisible until someone deliberately tries an ID that isn't theirs, which is exactly what an attacker does, typically within minutes, by incrementing a number in the URL or swapping a UUID they saw in a shared link.

A common but mistaken "fix" is switching sequential IDs to unguessable UUIDs. This raises the cost of guessing, you can't just increment to, but it enforces exactly nothing, because it changes only how hard the ID is to find, not whether the server checks the caller's right to use it once found. And UUIDs leak constantly: through server logs, through Referer headers when a page links out, through screenshots and shared links, through the client side JavaScript itself once it has the ID in memory. "Hard to guess" is never a substitute for "authorized", treat it as zero defense and you'll size the real fix correctly.

The reason this rung sits directly on top of Part 4 is that query layer scoping is the actual structural cure. If every fetch is scoped to the caller's org and ownership as a mandatory query constraint, then for someone else's order returns nothing, IDOR becomes impossible by construction, not by a check someone remembered to write. But there's a companion failure worth knowing by its own name: Broken Function Level Authorization (BFLA), where the object level check is actually fine, but a privileged action, an admin only endpoint, a bulk operation, an internal tool exposed by accident, has no action level gate at all. This is often a brand new endpoint nobody wired a policy check into, which is exactly the failure mode Part 2's deny by default posture exists to catch: fail closed means that forgotten endpoint refuses everyone loudly, instead of admitting everyone silently.

The practical skill this rung certifies is the audit habit: enumerate every "fetch by ID" endpoint and every state changing endpoint in a system, and for each one, name out loud the ownership/relationship check and the action level check that must both hold. Then find the one endpoint quietly relying on the role check alone, with no object level scope behind it, that's your IDOR, waiting.

Worked example. A file sharing app has. The route checks requireAuth (are you logged in at all) and nothing else, then does:

Any logged in user, free tier, paid tier, doesn't matter, can download any document in the entire system by guessing or discovering IDs. There is no role check to even look wrong; the object level check is simply absent. The audit habit catches this: walk the route table, find, ask "what proves the caller may access this document," and the honest answer is "nothing does." The fix is Part 4's pattern: where the query requires the caller to be the owner, a collaborator, or a member of the document's org, turning "any logged in user" into "only users the query's WHERE clause admits."

Self quiz.
Why does switching from sequential integer IDs to UUIDs fail to actually fix an IDOR vulnerability?
Why is IDOR unusually easy to ship compared to other classes of bugs, what makes the broken code look complete?
What's the difference between IDOR/BOLA and BFLA, and which earlier posture (Part 2) is most relevant to catching BFLA specifically?

Part 6, Composing Scopes: Role, Org, Resource.

Handle: Role ∧ org ∧ resource, every term from trusted state, one AND that's false denies the whole request.

Real world authorization decisions are almost never a single check. They're the composition of several independent scopes that all have to hold simultaneously. Break a realistic decision apart and you'll typically find three distinct questions layered on top of each other. Role scoped: does the caller's role even permit this class of action, can an action be performed by someone with this role at all? Org or tenant scoped: does the target object live inside the caller's own organization, so that a legitimate admin of Org A can't reach into Org B just because they're "an admin"? Resource scoped: does the caller specifically own this object, or hold an explicit grant, share, or membership on it, beyond just being in the right org?

The decision is the logical AND across all of them: deny if any one scope fails, no matter how convincingly the others pass. An admin role plus the wrong org still denies. The right org plus no personal grant on a private resource still denies. Every one of these terms has to be derived from trusted server state, the org from the authenticated session, ownership from the row you actually loaded, the role from your own policy store, never from a value the client supplied about itself. Trusting a client supplied tenantId on a request is a one line cross tenant breach: an attacker just states the org they want to be treated as, and if your code takes their word for it, the entire scoping discipline collapses at the first term.

The scopes aren't redundant with each other, and it's worth being precise about why, because "we already check X, so we don't also need Y" is exactly the reasoning that leaves a gap. Ownership without a tenant filter still leaks across organizational boundaries if two orgs ever reference overlapping object identifiers (not as rare as it sounds, think shared vendor catalogs, or objects created before a tenancy model existed). A tenant filter without an ownership check lets any member of an org read every colleague's private records, which might be fine for a shared team wiki and catastrophic for HR documents living in the same database. Each scope closes a distinct kind of leak; dropping any one of them re opens exactly that kind.

This is also where Part 4's query layer discipline and this rung's composition meet in practice: the cleanest implementation applies org scope and ownership scope as actual query constraints (baked into the WHERE clause, per Part 4), and reserves the role check for the coarse, cheap, early action type gate at the route. And this composed predicate is precisely what Part 7's capability endpoints will evaluate to answer "what may this specific user do to this specific object", so getting the composition right here is a prerequisite for everything that follows, not an isolated concern.

The intermediate skill this rung certifies is the ability to take a real sounding business rule, "a team lead may reassign a ticket only within their own team, and only if the ticket isn't locked", and decompose it cleanly into role (team lead) AND org/team scope (within their own team) AND resource scope (the ticket's team membership) AND resource state (not locked), with every one of those four terms sourced from data the server itself trusts, not from anything the request claims.

Worked example. A project management tool has this rule: "A project manager can reassign a task to any teammate, but only within a project they manage, and only if the task isn't already marked done." Decomposed:

Notice each term is independently falsifiable, and any single false denies the whole request regardless of how strongly the others pass. A project manager (role yes ) in the right org (org yes ) who does not manage this specific project (resource no ) is denied, even though "project manager" sounds like it should be enough, and in a role only system it would be. That gap, role only systems granting access based on job title rather than relationship to the specific object, is exactly what resource scoping exists to close.

Self quiz.
Why doesn't an org scope check make a resource scope (ownership) check redundant, or vice versa? Give the specific leak each one alone would allow.
Why is it dangerous to derive the org scope term from a value the client includes in the request body, even if that value is usually correct?
Take the rule "an editor may publish an article only if they authored it or are a senior editor in the article's org, and the article is in draft status." Decompose it into its role / org / resource / state terms.

Part 7, Capability Endpoints.

Handle: Don't reimplement the rules in the client, ship the answers; the frontend reads flags, the server keeps the truth.

Everything so far has been about the server side of the seam: denying by default, centralizing the policy, pushing checks to the query, closing IDOR, composing scopes correctly. Now cross to the other side, because the client genuinely, legitimately needs to know things before it sends a request, should the "Delete" button render at all, should "Approve" be greyed out, should the amount field on a paid invoice be editable. None of that can wait for a failed request to bounce back with a 403; that's a broken user experience, not a security boundary being exercised as intended.

The wrong way to give the UI that foreknowledge is to teach it the rules, to write in a React component. The instant you do that, you've recreated Part 1's two place problem one layer further up the stack, except now it's dressed as a performance or convenience decision rather than an obvious duplication. The server and the client can drift, and will, the same way any two independently maintained rulebooks drift.

The fix is structural, the same way it was in Part 3: you don't solve this with a code review reminder to "keep both places in sync." You solve it by making the second place impossible to build in the first place. The UI is not allowed to contain permission logic. Its only legal move is to call an endpoint that runs the real policy function, the exact same can from Part 3, against the real subject and the real resource, and read off whatever it says. This is a capability endpoint.

Two shapes cover almost every real case, and most systems need both. Per resource capabilities, attached to a resource's own API response:

The UI renders the amount field read only because canEdit is false, not because it independently reasoned out that paid invoices lock. If the business rule for "when can an invoice be edited" changes next quarter, it changes in exactly one function, and every client that reads it, web, mobile, an internal admin tool nobody remembers exists, picks up the new behavior on its next fetch, with zero redeploys.

Global capabilities, for UI chrome that isn't tied to any one record, should the Billing tab show in the nav at all, should "Invite teammate" appear anywhere:

fetched once per session and re fetched on events that could plausibly invalidate it (a role change, an org switch).

The non negotiable property both shapes share: every boolean in that JSON came from calling the exact same policy function the enforcement path calls. A capability endpoint isn't a second opinion, it's the first opinion, published early so the client doesn't have to guess. The implementation should look like a thin, boring loop over real calls, never a "smarter," faster reimplementation:

The temptation to special case the common outcomes for speed is real, especially once you're attaching this to a list of a hundred rows, resist it by batching the underlying decision and resolving relationships in bulk, not by forking the logic. A "faster" reimplementation is a second policy in a trench coat, and it will drift exactly like every other duplicated rule in this course has.

Hold the security line carefully here, because this is where teams get hurt. Capabilities are a rendering hint for a cooperating client, they answer "should I show this," never "should I allow this." An attacker doesn't cooperate; they'll call the mutation endpoint directly regardless of what the capability map said, so the enforcement check at write time must run again, independently, every single time, using the identical can call. Never accept a capability value the client echoes back in a request body  as evidence of anything, that's just client input wearing a permission shaped costume, and it deserves exactly as much trust as any other client input, which is none until re verified server side.

Worked example. A document sharing app has a Document with owner, editors, viewers, an org admin override, and a locked state that blocks edits regardless of role. The capability builder:

The frontend consumes this and deletes an entire block of prior logic: no more scattered through the component tree. It becomes. When the product team later adds "org admins can always edit, even locked docs, for compliance review," that rule is added once, inside can, and the UI needs no changes at all, the next fetch of capabilities.canEdit simply reflects the new rule.

Self quiz.
Why is it wrong to describe a capability endpoint as "a cache of permissions"? What's the actual difference between caching a result and computing a shortcut?
A route handler contains. What's broken, and what should replace it?
A capabilities response returns but the same JSON payload includes the document's full title and contents. What's actually wrong here, and which earlier part's mechanism should have prevented it?

Part 8, Killing Policy Drift.

Handle: If the button says yes, the endpoint must say yes, and a test, not a hope, is what guarantees it.

Parts 3 and 7 make drift structurally hard, routing both the enforcement path and the capability path through one can function means there's no second implementation sitting around waiting to diverge. But "hard" isn't "proven," and drift has a way of creeping back in through exactly the kind of shortcut that feels harmless in the moment: a capability response hand computed for one particular screen because "it's just this one case," an enforcement check that grows an extra condition the capability builder never learned about, a new action the client starts showing before the server side predicate for it is even fully wired up. None of these look like bugs when they're written. They look like small, reasonable, local decisions. Policy drift is the name for what happens when enough of those small local decisions accumulate: the capability answer and the enforcement answer start disagreeing, and the UI starts promising things the server refuses, or worse, hiding things the server would actually allow.

The advanced move at this rung is to stop treating "the two paths agree" as a design goal you hope holds, and start treating it as an explicit invariant you assert with a test: for every action on every resource, if the capability response says allow, the corresponding mutation endpoint must allow the identical request; if it says deny, the endpoint must 403. When both paths are genuinely wired to the same can call, this is true by construction, the test isn't there because you doubt the architecture, it's there to catch the moment someone, under deadline pressure, re forks the logic anyway. Tests exist precisely for the failure modes that don't announce themselves.

Concretely, this means two things have to be true at once. First, the enforcement point and the capability point need to reference the same action identifiers and the same policy function, not "conceptually the same rule, reimplemented," but literally the same function call, so the mapping between "what the capability checked" and "what the endpoint checked" is mechanical and traceable, not a matter of code review vigilance. Second, you write a consistency test: for a matrix of subjects and resources, hit the capability endpoint, then fire the actual mutation, and assert the two agree, every "allow" from the capability side is backed by a real "allow" from the enforcement side, and every "deny" is backed by a real 403.

That second half is worth sitting with, because it enforces the "capabilities are hints, not walls" contract from the other direction than Part 7 did. Part 7 said: don't let the client's echoed capability substitute for a server check. This rung says: prove that when the capability said deny, the server actually would have denied too, that hiding the button wasn't your only defense, dressed up to look like it had backup. A capability endpoint that says while the actual delete route has no real guard behind it isn't drift in the dangerous direction yet, but it's one refactor away from becoming exactly that, and the consistency test is what catches it before an attacker does.

This is genuinely the payoff of the whole course up to this point. Centralizing the policy (Part 3) and exposing it to the client faithfully (Part 7) were both worth doing on their own, but this rung is what lets you actually trust the result, change a rule in one place and know, because a test tells you so rather than because you hope so, that the button and the endpoint moved together.

Worked example. A consistency test for the invoice capability from Part 7:

This test doesn't assert what the rule is, it asserts that whatever the rule is, the two paths agree about it. If someone later adds a special case to the enforcement route ("also allow if the invoice was created in the last 5 minutes, for undo support") without updating can itself, i.e., they bypass the shared policy function and hand roll a condition directly in the route, this test starts failing the moment that condition diverges from what the capability builder reports, catching the drift in CI instead of in a security review six months later.

Self quiz.
Why isn't "both paths call can" by itself a guarantee that drift can never happen, even though it makes drift much harder?
What specific claim does the consistency test prove that Part 7's capability pattern alone does not?
A capability says, and the delete route has no actual guard, just a comment saying "// UI hides this button, should be fine." What's the risk, and how would this rung's test catch it before it becomes an incident?

Part 9, Testing Authorization.

Handle: Test what's refused, not what works, and make a policy less endpoint fail the build, not the pentest.

Authorization has a genuinely cruel property that no other kind of bug quite shares: the happy path always passes. A logged in user sees their own data. The demo works. Every authorization bug, the forgotten check, the dropped tenant filter, the role field that's mass assignable from a request body, lives exclusively in paths that nobody ever exercises during normal development or normal QA, because normal use never tries to access someone else's data. You cannot test authorization the way you test features, by driving the happy path and confirming the expected thing happens. The assertions that actually matter are the negative ones, the requests that must come back 403 or 404, and those are exactly the requests a feature focused test suite never thinks to send.

The core artifact for doing this properly is an authorization matrix: subjects crossed with resources and actions. Subjects should include, at minimum, the resource's owner, a peer in the same org who isn't the owner, an admin, a user in a different org entirely, and an unauthenticated caller. For each cell in that matrix, you deliberately populate a test and assert the expected outcome, and the cells that matter most, the ones production silently gets wrong most often, are the denied ones: the different org user, the wrong role peer, the anonymous caller. You back this with fixtures explicitly built to make cross tenant and cross user access easy to attempt in a test, two seeded orgs, two seeded users, objects belonging to one that the test tries to reach as the other, because if setting up that scenario is annoying, nobody will bother, and the exact gap that matters most goes untested. And every IDOR you ever find and fix earns a permanent regression test, because the missing scope that caused it has a way of growing back the next time someone touches that code path without knowing the history.

Two refinements separate an intermediate test suite from an expert one. First, make deny by default executable, not just a design principle someone remembers in code review. A CI check, a route inventory that fails the build the moment an endpoint ships with no policy binding attached, or a blunt instrument test that hits every route unauthenticated and asserts none of them return 200, turns "we should always add a check" from a hope into a gate that literally cannot be silently skipped. This is Part 2's fail closed posture, automated: instead of relying on a human to notice a missing check, the build itself notices.

Second, know the 403 versus 404 decision for what it actually is: a real information disclosure choice, not a style preference. Returning 403 ("forbidden") on a resource the caller doesn't even know exists confirms that the ID they guessed or found was valid, it just wasn't theirs. Returning 404 for both "doesn't exist" and "exists but not yours" hides that distinction entirely. Neither answer is universally correct, sometimes confirming existence is fine, sometimes it's a meaningful leak, but whichever you choose, your tests need to assert it consistently, because an attacker who can distinguish "404 for real objects I can't see" from "404 for objects that truly don't exist" via some other signal (response timing, a slightly different error body) has found a leak your explicit choice was supposed to close.

And the seam itself belongs in this suite too, Part 8's consistency test, that capabilities and enforcement can never disagree, isn't a separate concern from authorization testing; it is authorization testing, just aimed at the boundary between two subsystems instead of one. You know you've reached this rung when the majority of your authorization tests are assertions about what gets refused, and a brand new unguarded endpoint turns your build red before it ever reaches a pentest or, worse, a bug bounty report.

Worked example. A minimal but real authorization matrix for a Ticket resource:

Notice four of the six cases assert a denial, and those four are exactly the ones a happy path only test suite would never think to write, because they don't correspond to any feature anyone requested, they correspond to a boundary nobody wanted to cross but everyone needs held.

Self quiz.
Why does authorization resist being tested the same way features are tested, what's structurally different about the "happy path always passes" property?
What does it mean to make deny by default "executable," and how is that different from documenting it as a team convention?
Explain the 403 vs 404 tradeoff in your own words: what does each response leak or hide, and why must the choice be applied consistently rather than left to whichever engineer wrote a given route?

Part 10, The Authorization Seam.

Handle: One policy, three consumers, zero drift, the seam is an invariant you can draw on one page and defend to an auditor.

Zoom all the way out. Every rung before this one was a piece; this rung is the assembled architecture. The master design is a single policy layer, the can function from Part 3, now understood as the undisputed source of truth for the entire application, deliberately consumed by three distinct collaborators that each need a different shape of answer from the exact same underlying decision. The query layer (Part 4) consumes it as a filter, so that unauthorized rows are never fetched in the first place. The enforcement layer consumes it as a gate, so that unauthorized mutations are refused. The capability layer (Part 7) consumes it as a set of pre computed answers, so the client can render truthfully without ever re deriving a rule. All three read the same decisions, provably unable to disagree, per Part 8, sitting on top of deny by default as the floor (Part 2), and the whole assembly tested adversarially, per Part 9, rather than trusted on faith.

The first real judgment call at this altitude is where the seam physically lives in a given stack, because the mechanism genuinely differs by architecture, and choosing correctly is the difference between a design that fits naturally and one that fights the framework forever. In a monolith, it's usually a scoped repository layer or an ORM level policy hook, the pattern Part 4 walked through directly. In GraphQL, the natural home is field and object level resolver authorization, since GraphQL's execution model already resolves one field/object at a time, which maps unusually well onto per resource policy calls. In an architecture with a browser client that should never hold a raw database adjacent token, the seam often lives in a BFF (backend for frontend) that holds real credentials and re derives capabilities for a token free browser, a pattern that leans on identity concepts from the companion web auth material, since this course assumes the "who is this caller" question is already answered and picks up at "what may they do." Across services, it might be a shared policy module imported everywhere, or a policy as code sidecar (something like OPA) that every service calls over a fast local interface. Each of these places the query/enforcement/capability trio slightly differently, and the master level skill is choosing by the actual shape of your architecture, not by habit or by whatever the last codebase you worked in happened to do.

Three concerns separate a design that merely works in a demo from one that survives contact with production traffic and a real audit. Performance: attaching per resource capabilities to a list of a hundred rows is an N+1 permission evaluation trap waiting to happen if you call can naively per row per action, the fix is batching the underlying decision, resolving relationships in bulk before evaluating, and caching decisions within a single request (never across requests in a way that could serve a stale "allow" to a caller whose access just changed, know precisely when a decision is safely cacheable and when staleness would itself be a breach). Auditability and explainability: every consequential decision should be reconstructable after the fact, "denied because the object's org didn't match the caller's org", with grants and revokes logged and access genuinely reviewable, designed into the policy layer from the start rather than bolted on once compliance asks for it, which is always more expensive and always less complete. Composition with the neighboring layers: this seam consumes an already authenticated subject from the identity/authentication layer (who is this, established before authorization ever runs) and a permission model, RBAC, ABAC, ReBAC, whatever your organization has chosen, from the models focused authorization material this course sits above; the master level engineer can point to exactly where each neighboring concern plugs in, rather than treating "authorization" as one undifferentiated blob.

The actual deliverable at this altitude isn't a clever check or a clever library choice, it's a one page design of the seam that another engineer, or an auditor, could read cold and trust: what the policy source of truth is, its three consumers and how each one calls it, where physically in the stack it lives and why that placement fits this architecture, how drift between the consumers is prevented and proven (not just designed to be prevented), and how the whole thing performs and audits under real load and real scrutiny.

Worked example. A one page seam description for a multi tenant project management SaaS, roughly the artifact this rung asks you to be able to produce:
Policy source of truth: in, pure function, no I/O, unit tested directly (Part 3, Part 9).
Query consumer: Repository layer  takes callerScope (derived server side from session: userId, orgId, role) as a mandatory argument on every scoped finder; (Part 4, Part 6).
Enforcement consumer: Every mutating route calls can directly before touching the repository's write path; deny by default middleware wraps all routes with no explicit policy binding (Part 2, Part 5).
Capability consumer: for global chrome; capabilities block attached to every resource response, computed via the same can (Part 7).
Drift prevention: CI consistency suite runs the full subject no resource no action matrix against both the capability endpoint and the real mutation route, asserting agreement on every cell (Part 8, Part 9).
Placement rationale: Monolithic Rails style app, single database, repository layer scoping is the natural fit; no BFF needed since the client never holds a raw DB adjacent token.
Performance: Capability blocks on list endpoints batch resolve org/ownership relationships before evaluating can, avoiding N+1 lookups; decisions cached per request only.
Audit: Every can deny logs subject, action, resource ID, and the specific scope term that failed, to a structured audit log reviewed monthly.

That's the whole architecture, legible in eight lines, each one traceable to a specific rung of this course.

Self quiz.
Why do the query layer, the enforcement layer, and the capability layer need three different shapes of answer from the policy function, rather than all three just calling the same boolean returning can in the same way?
Give two different architectures (e.g., monolith vs. GraphQL vs. BFF fronted browser client) and explain why the seam would physically live in a different place in each.
Why is "designed in from the start" meaningfully better than "bolted on later" specifically for the auditability concern, rather than just generally being good software advice?

Closing the loop.

Ten rungs, one argument: an authorization system is not "the rules", it's the discipline that keeps every consumer of the rules reading from the same source. Part 1 named the risk (two places, one question). Parts 2 through 6 built the server side properly (fail closed, one policy, checked at the query, IDOR closed by construction, scopes composed correctly). Part 7 extended that same discipline to the client without ever letting the client compute a rule itself. Part 8 turned "the two sides agree" from a hope into a tested invariant. Part 9 gave you the adversarial testing habit that makes all of it trustworthy rather than merely well intentioned. Part 10 zoomed out to the whole thing as an architecture you could draw and defend.

If you can now look at any permission gated feature and immediately name where its policy lives, whether the query is scoped or fetch then filtered, whether the client re derives the rule or reads a capability, and whether a test would catch it if those two ever disagreed, you have the whole ladder, standalone.


Part 5. The Two Place Problem.

The Two Place Problem.
Every app answers "what may this user do?" in two places, the UI and the server, and they must come from one rule.

Tier: 1/10 The Two Place Problem Lesson handle:

Intuition.

Picture a bouncer standing outside a club, and a second bouncer standing at the bar inside, checking IDs again before pouring a drink. If the two bouncers use different rulebooks, one checks "21+", the other checks "looks over 18", you get a club where some 19 year olds drink at the bar but never should have gotten past the door, and some 22 year olds get carded twice and turned away by a confused inside bouncer working from a stale list.

That's every web app with authorization logic. There's a bouncer at the door, the UI, deciding which buttons to show, which pages to render, which nav items to grey out. And there's a bouncer at the bar, the server, deciding which database rows to return, which mutations to allow, which files to serve. Two bouncers, two rulebooks, two places the same question gets asked: "is this person allowed to do this thing?"

The moment those two rulebooks are written separately, one in a React component, one in an Express route handler, they will drift. Not might. Will. Someone adds a new role to the UI dropdown and forgets the server side check. Someone tightens a server rule for compliance and the UI still shows the now forbidden button, so users click it and get a confusing 403. The two places disagree, and disagreement between the two places is not a cosmetic bug, it is the shape of nearly every real world authorization vulnerability you will read about in a breach report.

This lesson is about naming that shape before you learn any of the fixes. You cannot fix a problem you haven't located. Once you can see "oh, there are two places, and they must agree," the rest of this guide is just increasingly rigorous ways to make agreement structurally guaranteed instead of hoped for.

What's actually happening.

Every request that touches permissions passes through two distinct systems, running at different times, on different machines, with different stakes.

Place one: the UI. This runs on the user's device, a browser tab, a phone app, after your JavaScript bundle has already been downloaded and is sitting in their memory. Its job is experience, not security. It decides: show the "Delete Project" button or hide it. Enable the "Approve Invoice" action or grey it out. Redirect away from before the admin page even renders. This is genuinely valuable work, a UI that shows fifty disabled buttons a user can never click is a bad UI. But everything the UI decides is a suggestion rendered in code the user fully controls. They can open dev tools, delete the disabled attribute, call your API directly with curl, or just read your bundled JS to find the endpoint you thought you'd hidden.

Place two: the server. This runs on infrastructure you control, after the request has already crossed the network and left the user's control. This is where the actual decision has to be enforced, because it's the last place before the resource (a database row, a file, a payment) is touched. If the server says yes, the action happens, full stop, regardless of what the UI showed.

Here's the trap: because both places are answering the same question, "can this user do this thing?", it is extremely tempting to write the answer twice. Once as in a React component. Once as in an Express route. They look almost identical. They were probably written by the same person in the same sprint. And they will still diverge, because they live in different files, get touched by different PRs, and nothing forces them to change together.

Consider the sequence of a single click, and notice how many independent chances there are for the two rulebooks to say different things.

Two separate rule copies must agree on every request, forever, or users hit dead end clicks, or worse, unauthorized actions slip through.

The diagram shows the benign failure mode: UI says yes, server says no, user gets a confusing 403. Annoying, but safe, the server is the real wall, so nothing bad happened, just a bad experience. The dangerous failure mode is the mirror image: UI says no (button hidden), but the request never actually gets checked server side, or the server side check is looser than the UI implied. In that world, the button being hidden was your only protection, and any user who bypasses the UI, which requires nothing more advanced than opening dev tools, walks right through.

This is why "the two place problem" is really a trust problem. The UI cannot be trusted, because it runs on hardware you don't own. The server can be trusted, conditionally, because it runs on hardware you do own, but only if it actually checks, every time, on every path that reaches the resource. The two place problem is what happens when a team quietly starts treating "the UI hid the button" as equivalent to "the server rejects the request." They are not equivalent. One is a hint. One is a wall. Confusing which is which is the seed of nearly every authorization bug in this guide.
Common misconception: "We hid the delete button for non admins, so non admins can't delete things." Hiding a button changes what a user sees; it does not change what a user's browser can send. Anyone with dev tools open, or a REST client, or five minutes reading your JS bundle, can fire the exact HTTP request the button would have fired. If the server doesn't independently re check permission on that request, the hidden button was never protecting anything, it was decoration.

There's a second, subtler version of the same misconception worth naming now because you'll meet it again later in this guide: "we checked permission at the top of the route handler, so we're safe." That's closer to correct, the server is at least in the loop, but it still leaves a gap if the actual data fetching logic further down the call stack doesn't independently respect that same scope. A route level check answers "can this user hit this endpoint at all?" It doesn't automatically answer "can this user see this specific row they asked for?" That distinction, checking at the route versus checking at the query, is exactly what Lesson 4 is for. For now, just notice that even within "the server," there can be more than one place the check needs to happen, which is a preview of why this guide eventually converges on a single policy function rather than scattered checks.

The workflow (copy this).

You don't need code yet to internalize this, you need a habit of locating every permission decision in a system before you judge whether it's handled correctly. Use this checklist whenever you're reading, reviewing, or designing a feature that touches "who can do what."
List every place a permission question gets asked. Grep your codebase (or read the design doc) for anything shaped like "if the user is X, allow/hide Y", role checks, ownership checks, plan tier checks, feature flags gated by role. Write each one down with its file and line, or its screen and control.
Sort each item into UI or server. Be honest about ambiguous cases, a Next.js server component that checks a session might feel like UI but actually run server side; a client side "middleware" redirect might feel like enforcement but is just a suggestion the user can skip by hitting the API directly.
For every UI side check, ask: "is there a server side check that enforces the same rule, independent of what the UI decided?" If the answer is no, or "I think so, somewhere," that's a gap. Flag it.
For every server side check, ask: "where does the rule itself live, is it a fresh if statement, or a call into one shared definition?" A fresh if statement is a second rulebook waiting to drift from the first, even if today it happens to match.
Trace one specific action end to end, the way the sequence diagram above does, from click to database write. Name every hop where a decision is made. This is the single highest value exercise in this lesson, do it for your riskiest feature (money movement, PII access, destructive deletes) before you do it for anything low stakes.
Write down the mismatch you find, in plain language, not as a ticket yet, just "UI hides X for role Y, but the server endpoint behind X doesn't check role at all" or "UI and server both check role, but they read it from different fields (user.role vs )."

That last step is the artifact this lesson asks you to produce.

Produce the artifact.

Pick one real feature from a codebase you know (your current job, a side project, or a well known open source app whose source you can read) that has a visible permission gated action, an admin panel, a "delete my account" button, an "invite teammate" flow, anything with a role or ownership check attached.

Write a short two place map, three to six lines, in this shape:

If you genuinely cannot find a server side check for a UI gated action, that is not a failure of the exercise, that's the exercise working. You've just found a real gap, and naming it precisely (which file, which endpoint, what's missing) is the deliverable. Keep this map; later lessons in this ladder will ask you to fix exactly this kind of gap, so a real example beats a hypothetical one every time.

Pitfalls.
Treating "the UI hid it" as equivalent to "the server blocks it." This is the whole lesson in one sentence, and it's worth repeating because it's the single most common authorization mistake in production code. Hidden is not denied.
Assuming a framework's routing guard is the same as a query layer check. A router that redirects unauthenticated users away from is doing UI adjacent work (often it even runs server side, e.g. Next.js middleware), but it typically checks identity, not fine grained permission on a specific resource. "Logged in" and "allowed to see invoice number 42" are different questions.
Writing the rule twice "for now" and meaning to unify it later. Later rarely comes. The moment a rule is written in two places, it has already started drifting, the only question is how long until someone notices.
Only testing the happy path through the UI. If your test suite only ever drives the app through rendered buttons, it will never notice that the server side check is missing, because the UI never lets you attempt the forbidden action. Testing authorization means attempting the action around the UI, direct API calls, changed IDs, forged roles. (Full treatment in Lesson 9.)
Confusing "checked somewhere on the server" with "checked at the right layer." As flagged above, a route level guard and a query level scope answer different questions. Don't let a passing route level check give you false confidence about row level access, that's Lesson 4 and Lesson 5's territory, but the seam starts here, in not knowing there are two places at all.
Forgetting that "the server" can itself become two places. If you have a REST API and a GraphQL API, or a web backend and a separate mobile backend, each surface that independently re implements the rule is a fresh chance for drift. The two place problem isn't strictly "UI vs server", it's "any two independent implementations of the same permission rule."

Terms used.
Authorization (authz): The question "what is this authenticated user allowed to do?", distinct from authentication ("who is this user?"). This guide is entirely about authorization; see the companion web auth guide for authentication.
Enforcement: The server side act of actually blocking or allowing an action based on a permission decision. Enforcement is what makes a rule real; a UI hint without enforcement is not a rule, it's a suggestion.
Client / UI layer: Any code running on infrastructure the user controls, browser JS, a mobile app binary, a desktop app. Can be inspected, modified, or bypassed by a sufficiently motivated user, so it cannot be the final word on any permission decision.
Server / trusted layer: Code running on infrastructure you control, which the user cannot directly inspect or modify. This is the only layer capable of true enforcement.
Drift: The state where two independent implementations of "the same" rule have quietly diverged, often invisibly, because each one still works fine on its own, and only a side by side comparison (or an exploit) reveals the mismatch.
Route level check: A permission check performed at the top of a request handler, before any business logic runs, answers "can this user hit this endpoint at all," not "can this user see this specific record."

Going deeper.
This lesson deliberately stays at "notice the two places exist." The next rung, Deny by Default, narrows in on how the server side wall should be built so that a missing check fails safe instead of failing open.
If you want the authentication half of the picture, how the server knows who is making the request in the first place, before it can even ask what they're allowed to do, that's covered in the companion web auth guide; this guide assumes identity is already established and picks up at "now what can they do."
The models focused authorization guide (the one this guide sits "above") covers the shapes of permission models themselves, RBAC, ABAC, ACLs, ReBAC, as data structures. This guide assumes you'll pick one of those models and instead focuses on the seam: how one server side policy, whatever model it's built on, ends up driving both data filtering and UI capabilities without drifting. Worth reading in either order, but they answer different questions.

Check yourself.

Q1: A button is disabled in the UI for non admin users. Is that sufficient protection for the action behind it? Why or why not?

No. Disabling a button only changes what the browser renders; it does nothing to the HTTP request the button would have sent. Any user can bypass the UI entirely, dev tools, curl, a REST client, and hit the underlying endpoint directly. The only real protection is a server side check that runs independent of whatever the UI decided to show.

Q2: Your team has a route level check  at the top of every admin endpoint. Does that fully solve the two place problem?

It solves the UI vs server half, actions are now enforced on the trusted server, not just hinted at in the client. But it doesn't automatically solve fine grained access: a route check answers "is this user an admin at all," not "does this specific record belong to a scope this admin can touch." If the underlying query doesn't also scope by tenant/owner/resource, you can still have a gap, just one layer deeper. That's the subject of Lesson 4 (query layer checks) and Lesson 5 (IDOR).

Q3: Why is "we'll unify the two rule copies later" a risky plan?

Because the moment a permission rule is written in two independent places, nothing forces them to change together. Every future edit to either copy is a fresh chance for the two to diverge, silently, with no error until someone notices a mismatch, often via a bug report or a security incident rather than a code review. "Later" requires someone to remember and prioritize an invisible problem, which is exactly the kind of task that keeps losing to visible, urgent work.

Q4: Is the two place problem strictly about "frontend vs backend"? Give an example where it isn't.

No, it's about any two independent implementations of "the same" permission rule. Example: a company with both a REST API and a GraphQL API in front of the same database, where each API layer has its own hand written permission check for "can this user edit this record." Both are technically "the server," both are trusted infrastructure, and they can still drift from each other exactly like a UI check and a server check can.

Q5: What's the difference between a UI side permission check and a server side one, in terms of what each is actually capable of guaranteeing?

A UI side check can only guarantee what gets rendered, it shapes experience, not security, because the code runs on infrastructure the user controls and can inspect or modify. A server side check, if actually present and exercised on every code path that touches the resource, can guarantee what happens, because it runs on infrastructure the requester cannot alter. Only the server side guarantee is a real wall; the UI side one is a hint that a well behaved client chooses to respect.

TL;DR.
Every permission decision gets asked twice: once by the UI (which controls what's shown) and once by the server (which controls what's enforced).
The UI runs on the user's device and can always be bypassed, it is a hint, not a wall.
The server is the only place that can actually enforce a rule, because it's the only layer the user doesn't control.
Writing the same rule twice, once in UI code, once in server code, guarantees eventual drift; nothing forces the two copies to stay in sync.
The dangerous failure mode is UI says no with no matching server check; the annoying but safe failure mode is UI says yes with server says no.
Even "the server" can silently become two places (REST vs GraphQL, web backend vs mobile backend), the real principle is "any two independent implementations of the same rule will drift."
A route level server check ("is this user an admin") is not the same guarantee as a query level check ("can this user see this specific row"), more on that starting in Lesson 4.
Habit to build now: for any permission gated feature, trace the click end to end and name every hop where a decision gets made, that's the two place map this lesson asks you to produce.
This lesson only names the problem. The rest of the ladder is about making one rule the only rule, so agreement becomes structural instead of hoped for.


Part 6. Deny By Default.

Deny by Default.
The server is the only real wall, the UI is just a hint, and the wall must deny unless something explicitly grants access.

Tier: 2/10 Deny by Default Lesson handle:

Intuition.

Picture two kinds of locks. An "allow list" lock ships open, anyone can walk through until someone remembers to install a bolt. A "deny by default" lock ships welded shut, nobody gets through until someone explicitly cuts a door for them.

Most authorization bugs are the first kind of lock installed by people who meant to build the second. A route handler gets written, it works, it ships. Nobody wrote the "and reject everyone else" branch because in testing there was only ever one kind of user, the developer, who has access to everything. The absence of a check reads as "fine" until a request arrives that the check was supposed to catch, and by then it's a CVE, not a code review comment.

Deny by default flips the default failure mode. Instead of "any request succeeds unless something stops it," the rule becomes "no request succeeds unless something explicitly allows it." When you forget to write a check, and you will, on some route, on some Friday, a default deny system politely 403s a legitimate user. A default allow system silently leaks somebody else's data. One of those failures gets a support ticket. The other gets a breach disclosure.

This lesson is about installing the welded shut lock everywhere a request enters your system, and treating anything in the UI that looks like a permission check as decoration, not enforcement.

What's actually happening.

There are really two separate claims bundled into "deny by default," and it's worth pulling them apart because they fail in different ways.

Claim one: the UI cannot be the wall. Anything that runs in a browser or a mobile app runs on hardware the user controls. They can read your JavaScript, they can call your API directly with curl, they can flip a hidden feature flag, they can replay a request with a different ID in the URL. A "Delete" button that's merely hidden with CSS for non admins isn't a security control, it's a UX nicety. The actual decision about whether the delete is allowed has to be re made on the server, on every single request, using information the server trusts (the authenticated session, not a client supplied role field). If your mental model is "the UI enforces access and the server just does what it's told," you don't have an authorization system, you have a suggestion system.

Claim two: on the server, the default outcome of "no matching rule" must be reject, not allow. This is a statement about how you structure the code, not just where the code runs. Two implementations can both run entirely server side and still differ enormously in safety:

The first function is a blocklist wearing an allow list's name. Every new user type, every new resource type, every code path that forgets to set isLocked correctly inherits access by omission. The second function only grants access along paths someone deliberately wrote. Add a new resource type tomorrow and it's unreachable until someone adds a rule for it, annoying in a ticket, catastrophic if it had been the other way around.

This is the same shape as network firewall design (default deny with explicit allow rules beats default allow with explicit block rules), and for the same reason: the set of things you can enumerate and get right today is finite. The set of things that might show up tomorrow, a new endpoint, a new role, a new integration calling your API, is not. A default deny posture makes "I forgot to handle this case" fail safe. A default allow posture makes it fail open.

The only path to "allow" is an explicit match, everything else, including errors and missing rules, resolves to deny.

That third branch, "rule errored or couldn't be evaluated", is the one people forget. If your permission check throws, times out, or returns undefined because a database lookup came back empty, what happens next? If the answer is "the request falls through to the handler," you've built default allow with extra steps. The check has to be structured so that any non affirmative outcome, false, null, undefined, exception, timeout, resolves to denial. This is why you'll often see authorization middleware wrapped in a try/catch that denies on error, rather than trusting that the happy path is the only path.
Common misconception: "We check permissions in the route handler, so we're covered." Checking somewhere server side is necessary but not sufficient. If the check is a scattered sprinkled at the top of some handlers and forgotten on others, especially ones added later, or ones reached through a less obvious path like a bulk export endpoint or a webhook replay, you have partial coverage, which from an attacker's perspective is the same as no coverage. Deny by default means the absence of a check is itself a denial, not that a check exists somewhere in the codebase. We'll formalize "one policy everyone calls" in Lesson 3; this lesson is about making sure that whatever calls it fails closed.

There's a second, subtler place default allow sneaks in: through inheritance and inference rather than an explicit bug. A role hierarchy where "admin implies editor implies viewer" is fine as an explicit design, but if a new permission is added to "editor" without anyone deciding whether "admin" should also get it, you're relying on the hierarchy to correctly propagate a decision nobody actually made. Deny by default extends to this: new capabilities should require an explicit decision about who has them, not silently ride along on an existing role because the code happened to be structured that way.

The workflow (copy this).

A repeatable way to apply deny by default when you're building or auditing a route:
Identify every entry point, not just the ones with a visible UI button. Routes, webhooks, background jobs triggered by user input, GraphQL resolvers, admin CLI commands that take a user supplied ID, bulk/export endpoints. Anything an external caller can reach.
For each entry point, ask: what does the server know about the caller? Not what the client claims (a role field in a request body is a claim, not a fact), what the server independently verified: the authenticated user ID from a validated session/token, and whatever you look up about that ID in your own store.
Write the check as a positive match, not a negative filter. Enumerate the conditions under which access is granted. If none of them match, the function returns deny, don't write a function whose default return value is true or allow.
Make "couldn't determine" equal "deny." Wrap the check so that exceptions, missing data, and timeouts resolve to denial, not to falling through to the handler. If a permission lookup fails, that is not the same as a permission granted, and your code should not treat it that way.
Verify the UI hint and the server wall independently. Hide the button, sure, but then, without touching the UI, call the endpoint directly (curl, Postman, browser devtools network tab replaying with a different ID) as a user who shouldn't have access, and confirm the server itself rejects it. If it doesn't, the UI was your only lock.
Add the negative test before you ship. A test that asserts "user B cannot read user A's resource" is worth more than five tests asserting the happy path works, the happy path is what everyone tests anyway. (Full adversarial testing is Lesson 9; for this lesson, at minimum write the one negative case for whatever you just built.)

Produce the artifact.

Take one real route or resolver in your codebase that currently has no authorization check, or one you suspect is UI only. Produce two things:

1. A one paragraph "trust boundary" note naming: what the server currently trusts as the caller's identity (session? JWT claim? nothing?), and what, if anything, currently stops a request for someone else's data from succeeding.

2. A default deny guard function for that route, following the shape in this lesson: explicit allow conditions, implicit deny, and a wrapper that treats any exception or missing lookup as deny. Something like:

Then write the one negative test described in step 6 above and confirm it fails against the old code (proving the gap existed) and passes against the new guard.

Pitfalls.
Treating a hidden UI element as a control. on a button is UX. It communicates nothing to the server. Assume every button click can be replayed as a raw request with the disabled state stripped off.
Default parameters that quietly mean "allow." A function signature like bakes an allow by default assumption into the API itself, any caller who forgets the third argument gets an open door. Prefer signatures where omission can't accidentally mean permissive.
Trusting client supplied role or org fields. If a request body includes and your handler reads that instead of looking up the authenticated user's actual role server side, you've let the client assign its own permissions. The server must derive identity and role from something it verified (session, validated token), never from arbitrary request payload fields.
Catch blocks that swallow errors and continue. followed by code that proceeds as if the check passed is a fail open bug hiding as error handling. If the check can't run, the request can't proceed.
New features inheriting access through an unrelated code path. A new "export all records" endpoint that reuses an existing data fetch function which itself has no scoping, because the original endpoint enforced scoping earlier in the pipeline, at the route, not in the function that actually touches the database. This is why Lesson 4 pushes the check down to the query layer: a check that lives too far from the data is easy to bypass by taking a different path to the same data.
Assuming "not linked in the UI" means "not reachable." Old admin endpoints, debug routes, and internal tools that were never removed are reachable by anyone who guesses or finds the URL, regardless of whether your current UI links to them.
Conflating authentication with authorization. Confirming who someone is (login succeeded) is not the same as confirming what they're allowed to do. A default deny posture on the "what" question is required even for fully authenticated, legitimate users, logging in doesn't grant blanket access, it just tells you whose access to look up.

Terms used.
Fail closed / fail open, When a check cannot complete (error, timeout, missing data), "fail closed" means the system denies the action; "fail open" means it allows it. Security sensitive checks should always fail closed.
Default deny / default allow, The posture a system takes toward requests that don't match any explicit rule. Default deny rejects them; default allow permits them. This lesson argues every authorization boundary should default deny.
Trust boundary, The line in your system across which data changes from "attacker controlled" to "server verified." A client supplied role field is on the untrusted side of that line; a role looked up server side from an authenticated user ID is on the trusted side.
Enforcement point, The specific place in code where an allow/deny decision is actually acted on (as opposed to just computed or displayed). A UI element that's disabled is not an enforcement point; a server check that returns 403 is.
IDOR (Insecure/Broken Object Level Authorization), Covered in depth in Lesson 5, but relevant here: it's the class of bug that results directly from default allow, a request for succeeds regardless of who's asking, because nothing explicitly checked ownership.

Going deeper.
The OWASP Top 10's "Broken Access Control" category and the API Security Top 10's "Broken Object Level Authorization" entry are both, structurally, catalogs of default allow failures, worth reading once you've internalized this lesson, to see the same pattern recur across dozens of real incidents.
The network security ancestor of this idea is firewall default deny policy: block all traffic, then explicitly permit known good ports/hosts, rather than allow all traffic and explicitly block known bad ones. The reasoning transfers almost word for word to application authorization.
Lesson 3 ("One Policy, One Source of Truth") builds directly on this: once every check fails closed, the next problem is making sure there's exactly one place that check logic lives, so the UI and server can't drift apart on what "explicitly granted" even means.

Check yourself.
A junior engineer says: "We're fine, the delete button only shows up for admins in the UI." What's wrong with resting on that alone?
Nothing about the UI can stop a request from reaching the server, a user can call the delete endpoint directly with any HTTP client, bypassing the button entirely. The UI hiding the button is a UX nicety, not an enforcement point. The server must independently verify, on every request, that the authenticated caller is allowed to perform the delete, using server verified identity/role data, not anything the client claims.
Two authorization functions both run entirely on the server. One returns true unless a rule matches (an explicit blocklist). The other returns false unless a rule matches (an explicit allowlist). Why does location alone not make either one safe?
Running on the server only satisfies "the client can't bypass this by editing local code", it says nothing about what happens when no rule matches. The blocklist shaped function silently grants access to any case its author didn't anticipate (new roles, new resource types, edge cases), it fails open. The allowlist shaped function rejects anything not explicitly reasoned about, it fails closed. Deny by default requires the second shape specifically, not just server side placement.
A permission check function throws an exception because a database lookup for the user's org membership times out. What should happen to the request, and why?
The request should be denied. A failed or incomplete check is not evidence of permission, it's an unknown, and an unknown must resolve to deny, not to falling through and letting the handler proceed as if the check had passed. This usually requires explicitly wrapping the check in error handling that denies on any exception, rather than trusting the "happy path" is the only path execution can take.
Why is a client supplied field in a request body dangerous even if the server checks it before allowing an action?
Because the client fully controls what's in its own request body, a caller can set that field to anything, regardless of their actual assigned role. Checking it still runs server side code, but the data being checked crossed the trust boundary from an untrusted source. The server must derive role/identity from something it independently verified, a validated session or token, looked up against its own store, not from arbitrary fields in the incoming payload.
A new "bulk export" endpoint reuses an existing data fetch function that has no built in scoping, because the original caller of that function enforced scoping earlier, at its own route. What failure mode does this illustrate, and which later lesson addresses the fix?
This illustrates access being inherited through an unrelated path rather than explicitly re verified, the new endpoint silently gets unscoped access because the check lived too far from the actual data access. It's still "deny by default" in spirit but implemented in a way that's easy to bypass by routing around the one place the check happened to be written. Lesson 4 ("Check at the Query Layer") addresses this directly by pushing the check down into the data access layer itself, so any caller of that function, old or new, gets the scoping automatically.

TL;DR.
The UI is a hint, not a wall. Anything a client can see or run, a client can also route around, the server is the only enforcement point that counts.
On the server, structure checks as explicit allow lists: enumerate what grants access, and let anything unmatched fall through to deny.
Never let "the check didn't run" or "the check errored" be equivalent to "the check passed." Fail closed, always.
Never trust client supplied identity or role fields in a request payload, derive them server side from a verified session or token.
New endpoints, roles, and resource types don't inherit safe defaults automatically, each one needs an explicit decision, or it should be unreachable until someone makes one.
Test the negative case directly: as a user who shouldn't have access, hit the raw endpoint (not the UI) and confirm you get denied.
A check that lives at the route but not at the data access layer is bypassable by any new code path that reaches the same data a different way (see Lesson 4).
Default deny is the same principle as firewall policy: block everything, explicitly permit the known good, not the reverse.


Part 7. One Policy Source Of Truth.

One Policy, One Source of Truth.
Every layer that needs a permission answer asks the same function, that's the whole trick.

Tier: 3/10 One Policy, One Source of Truth Lesson handle:

Intuition.

Picture a mid size app after eighteen months of feature work. Somewhere in a route handler there's. Somewhere in a service class there's. Somewhere in a React component there's. Somewhere in a background job that republishes scheduled posts there's no check at all, because nobody thought a cron job needed one.

None of these people are wrong on their own terms. Each one solved the problem in front of them. But now there are four independent guesses about what "may this user delete this post?" means, written by four people (or the same person on four different days) who were not looking at each other's code. They will not stay in sync. Someone adds a "co author" role next quarter and updates the route handler, forgets the React component, and now co authors see a delete button that 403s. Someone fixes the org check in the service class but the cron job still has none, and a scheduled post from Org A gets silently republished under Org B's account because nobody re derives the org boundary there either.

This is the natural failure mode of authorization logic: it is short, it is tempting to inline, and it is needed in a dozen unrelated places, so it gets copy pasted and subtly re derived a dozen times. The fix is not "be more careful." The fix is structural: write the decision once, as a function every one of those four call sites invokes instead of reasoning for itself. If there is only one place where "may Alice delete this post?" gets computed, there is only one answer, and the four call sites cannot disagree because none of them is allowed to have an opinion, they can only ask.

What's actually happening.

Rung 1 named the two place problem: the UI and the server both answer the same permission question, and when they answer it independently they drift. Rung 2 established the posture the server side answer must take: deny unless something explicitly grants access. This rung is where those two ideas become a concrete piece of software: a policy function, conventionally something like, that is the only code in the entire system allowed to decide permission questions.

The shape is almost embarrassingly simple:

Every place that used to contain an inline permission check instead calls this function and obeys the answer. The route handler calls it before performing the delete. The capability endpoint (which you'll build in rung 7) calls it to tell the frontend whether to render the delete button. The background job calls it before republishing on someone's behalf. A future GraphQL resolver, a future CLI admin tool, a future webhook handler, all of them call the same function. None of them re derive the rule.

This does three things at once, and it's worth separating them because they're easy to conflate:

It kills drift by construction, not by discipline. The two place problem doesn't get solved by everyone remembering to keep their checks in sync, that's the discipline that already failed in the opening scenario. It gets solved by removing the opportunity to diverge. If there is physically only one if statement in the codebase that decides, two call sites cannot compute different answers to it, because there is only one computation. This is the same move as "single source of truth" in data modeling, applied to logic instead of state.

It makes the policy legible. Before centralization, "what can a co author do?" is a question you answer by grepping the codebase for every place that mentions roles, ownership, or org IDs, reading each one in context, and mentally reconstructing the rule. After centralization, it's a question you answer by opening one file. This matters more than it sounds like it should, a policy you can't read in one sitting is a policy nobody can safely change, because nobody can be confident they've found every place it needs updating.

It makes the policy testable as a unit. A permission rule buried inside a route handler can only be tested by simulating an HTTP request, standing up middleware, and inspecting a response code, slow, indirect, and coupled to transport concerns that have nothing to do with the actual decision. A permission rule that's a pure function taking a user, an action, and a resource can be tested by calling it with fixtures and asserting on the return value. This is what makes rung 9's adversarial testing (dozens of subject no resource no action combinations) tractable instead of a maintenance nightmare, you're testing one function, not simulating dozens of code paths that each happen to contain a permission check.

None of this requires a specific library. Ruby shops reach for Pundit, JS/TS shops reach for CASL, some teams adopt a policy as code engine like Oso or OPA, and plenty of teams just hand roll a module of functions. The library is a convenience, not the point. The point is the shape: one function (or one tightly scoped module of functions with one entry point per resource type) that every consumer calls, and nowhere else in the codebase reasoning independently about roles, ownership, or org membership.

Four call sites, four independently re derived, or absent, answers to the same question.

Same four consumers, but now they all ask the same oracle instead of guessing.
Common misconception: "I've centralized my auth logic, I have an auth.js file with a bunch of permission checking functions in it." Having permission code collected in one file is not the same as having one function every caller invokes. If auth.js exports canDeletePost, isOwnerOfPost, and canModerate, and the route handler calls one of them while the capability endpoint composes a different combination of them, you still have drift, you've just moved the divergence point from "scattered across the codebase" to "scattered across one file." The test isn't proximity, it's whether there's a single call, with a single signature, that both enforcement and rendering pass through unmodified.

The workflow (copy this).
Inventory every place a permission decision currently gets made. Grep for role checks, ownership comparisons, org/tenant comparisons, and any conditional that gates a mutation or a UI element. Don't fix anything yet, just list the call sites and, for each, write in plain English what question it's answering ("may this user edit this invoice?").
Group the questions by resource and action, not by where the code happens to live. You'll usually find the same question, "may this user delete this post?", asked in three or four places with three or four slightly different implementations. That's your evidence for centralizing.
Design the policy function's signature before writing any logic. Decide what a "subject" is (the authenticated user, plus whatever trusted attributes, role, org ID, travel with them), what an "action" is (a string identifier like, not a free form description), and what a "resource" is (the loaded object the action targets, or null for actions that aren't object scoped, like ). Keep the signature uniform across every resource type so callers don't need resource specific knowledge to call it.
Write the policy function so it depends only on trusted inputs. It should read the subject's role and org from the authenticated session/token, never from a value the client is asserting about itself, and read the resource's ownership/org fields from the record the server loaded, not from request parameters. A pure function of with no I/O of its own is easiest to test and hardest to get wrong; if it needs to look something up, pass that data in already loaded rather than having the policy function reach out and fetch it.
Migrate one call site at a time, starting with the one you trust least. Replace the inline check with a call to the policy function, run the existing tests, and confirm behavior is unchanged before moving to the next site. Resist rewriting the policy's actual rules mid migration, first get everyone asking the same oracle, then improve what the oracle says.
Delete the old inline logic as you go, don't leave it "just in case." A dead sitting next to a new can call is exactly the kind of orphaned logic that gets reawakened by a careless merge six months from now.
Add a lint rule or code review checklist item that flags new inline permission checks. Centralizing once is easy; the discipline that keeps it centralized is catching the next that someone adds under time pressure instead of importing can.

Produce the artifact.

Take one resource type from a real or example app (posts, invoices, tickets, pick something with at least an owner, a role gated action, and an org boundary) and produce:
The inventory, a short table of every place in the (real or hypothetical) codebase that currently answers a permission question about that resource, what question it answers, and whether it currently agrees with the others.
The policy function, written out in your language of choice, with a signature like, covering at least three actions (e.g., read, update, delete) and demonstrating the role ∧ ownership composition (full composition with org scope arrives in rung 6, for now, at least ownership plus one role gated action).
Two call sites rewritten to use it, one enforcement call (inside a route handler or service method, throwing/returning 403 on false) and one rendering call (deciding whether to show a UI affordance), showing that both consume the identical function with no resource specific duplication.

The artifact should make it obvious, to someone who didn't write it, that there is exactly one place the actual rule lives.

Pitfalls.
Fake centralization. As covered in the misconception above: a folder of loosely related permission helper functions is not a single source of truth unless every caller goes through the same entry point. If two callers can each pick a different helper and get a different answer for the same conceptual question, you haven't solved the problem.
Letting the policy function fetch its own data. If can reaches into the database to load the resource or look up the user's org, it becomes slow, hard to test without mocking a database, and tempts callers to pass in stale or client supplied IDs "for convenience." Load the resource with your normal, already scoped data access, then pass the loaded object into can. Keep the function pure.
Trusting client supplied fields inside the policy. If can checks but subject.orgId was read from a request body instead of the authenticated session, you've built a policy function that a client can defeat by lying about its own org. Every input to the policy must trace back to something the server independently verified.
Special casing "just this once." The route that skips the policy check because "it's just an internal endpoint" or "the frontend already filters this" is exactly the gap rung 2's deny by default posture exists to close, and it's the gap that turns into an IDOR in rung 5. If an action needs a permission decision, it goes through can, no exceptions carved out for convenience.
Conflating "centralized" with "simple." Centralizing the policy doesn't mean flattening genuinely different rules into one giant conditional. It's fine, expected, even, for the policy module to have per resource type logic internally. The invariant isn't "one line of code," it's "one call site per decision, everywhere that decision is needed."
Forgetting non HTTP callers. Background jobs, scheduled tasks, admin scripts, and message queue consumers all perform actions on behalf of users or the system, and they need to call the same policy function as the HTTP path. It's easy to build the policy layer, wire it into your routes, and ship, while a cron job still contains the old inline check, or none at all.

Terms used.
Policy function, the single function (commonly named can, sometimes an "ability" or "guard" object) that every part of the system calls to answer "may this subject perform this action on this resource?"
Subject, the authenticated actor whose permissions are being evaluated: a user, plus whatever trusted attributes (role, org membership) the server has verified about them.
Action, a stable identifier for what's being attempted (e.g., ), not a free form string that varies between call sites.
Resource, the specific object the action targets, loaded from trusted server side data access, or null for actions with no single target (like creating a new record).
Enforcement path, the code that actually performs (or refuses) the mutation; it must call the policy function and obey false by refusing the action.
Capability path, the code that tells the client what it may do, so the UI can render accordingly (built out fully in rung 7); it must call the same policy function as the enforcement path.
Drift, the state where two consumers of "permission logic" produce different answers to what should be the same question, because they're not actually asking the same underlying function.

Going deeper.
Read the source of a real authorization library in a language you know, Pundit's Scope/policy classes for Ruby, or CASL's Ability definitions for JS, not to adopt the library necessarily, but to see how a mature project drew the line between "policy definition" and "everything that consumes it."
Look at how your own team's codebase (or any open source app you have handy) currently answers permission questions. Do the grep for role checks exercise from step 1 of the workflow for real, on real code, and see how many independent implementations of the same rule you find. It's usually more than expected.
Rung 6 (Composing Scopes) revisits this policy function and shows how to compose role, org, and resource scopes inside it cleanly rather than as one large tangled conditional, worth previewing once this rung's single function discipline feels solid.

Check yourself.
Why doesn't collecting all your permission checking helper functions into one auth.js file solve the two place problem?

Because collecting them in one location doesn't force every caller to go through the same entry point. If different callers can invoke different helper functions (or combine them differently) to answer what's conceptually the same question, they can still compute different answers, the divergence has just moved into one file instead of being scattered across many.
What should the policy function's inputs be, and where should each one come from?

Subject, action, resource. The subject's identity and trusted attributes (role, org) come from the authenticated session/token, never from client supplied fields. The resource comes from an object the server already loaded via its normal (scoped) data access, not from raw request parameters. The action is a fixed identifier, not something derived at the call site.
Why is it valuable for the policy function to be a pure function with no database access of its own?

It makes the function trivially unit testable (call it with fixtures, assert on the return value, no mocking a database or simulating HTTP), it keeps the decision fast since it doesn't add its own I/O, and it forces every input to arrive as an already loaded, already trusted value rather than tempting callers to let the policy function fetch (and potentially trust) something on its own.
A code review finds a background job with an inline permission check that predates the new can function. Why does this matter even though the job "isn't user facing"?

Because it's still performing an action that needs an authorization decision, and it's now a second, unsynchronized source of truth. If the policy rules change (a new role, a tightened ownership rule), this job won't inherit the change, and it can silently diverge, acting on behalf of a user or org in a way the centralized policy would now refuse.
What's the practical payoff, later in this ladder, of having centralized the policy now?

Rung 7's capability endpoints can call the exact same function the enforcement path uses, so the UI's "what can I do" answer and the server's "what will I allow" answer are structurally the same computation. Rung 8's drift prevention and rung 9's adversarial testing both become tractable because there's one function to test and one place to prove the enforcement and capability paths agree, instead of an unbounded number of scattered checks to audit.

TL;DR.
Every permission decision in the system should be computed by exactly one function, conventionally, and nowhere else.
Enforcement (route handlers, service methods, background jobs) and rendering (capability endpoints, UI gating) must call that same function, not independently written equivalents.
This kills the two place drift problem structurally: if there's only one computation, there's only one answer, so divergence isn't a discipline problem anymore, it's architecturally impossible.
The policy function should be pure: subject attributes from the authenticated session, resource data from already loaded server side objects, never from client supplied fields.
Centralizing doesn't mean flattening all rules into one conditional, internal per resource type logic is fine, as long as there's one call site per decision across the whole system.
Collecting checks into one file isn't the same as centralizing them, the test is whether every caller invokes the same entry point, not whether the code is nearby.
Watch for non HTTP callers (jobs, scripts, queue consumers) that quietly keep their own inline checks after the "main" migration is done.
This rung is what makes rung 7 (capability endpoints), rung 8 (drift proofing), and rung 9 (adversarial testing) tractable, they all lean on there being exactly one function to call and to test.


Part 8. Check At The Query Layer.

Check at the Query Layer.
Push authorization down from the route into the data access so the query itself returns only rows the caller may see.

Tier: 4/10 Check at the Query Layer Lesson handle:

Intuition.

Picture two ways to guard a filing cabinet. In the first, a clerk stands at the door: before you walk in, they check your badge, and if it's good, you're free to rummage through every drawer. In the second, the drawers themselves are locked, and your badge only opens the drawers assigned to you, the room has no guard at all, because it doesn't need one.

The clerk at the door model is what most route level authorization looks like: a middleware checks "is this user logged in, and do they generally have permission to hit this endpoint?" and then waves the request through to a handler that fetches whatever it fetches. The locked drawers model is query layer authorization: the permission check isn't a gate in front of the data access, it's baked into the data access. The query for "get invoice number 4471" isn't, it's. If the invoice belongs to someone else's org, the query returns nothing, not a 403, not a redacted object, nothing. As far as the database is concerned, that row doesn't exist for this caller.

This is a small syntactic shift with a large structural consequence: it turns authorization from a decision the route makes about the data into a constraint the data access carries with it. Every path to that table, the main handler, the CSV export written six months later, the admin script someone writes at 2am to "just check one thing", goes through the same constrained access and inherits the same guarantee, without anyone having to remember to add a check.

What's actually happening.

Route level authorization checks a general fact and then trusts the handler with specific data. The check at the top of the route answers "can this user hit at all?", which is almost always yes, because most authenticated users can hit that route for some invoice. The question that actually matters, "can this user see this particular invoice?", never gets asked, because by the time the handler has the specific ID, the authorization middleware has already finished its job and moved on.

This is the mechanical root of IDOR (you'll meet it by name in the next lesson): the route is guarded, the row is not. Query layer authorization closes that gap by moving the check to the place where the specific row actually gets selected, the data access layer, not the HTTP layer.

Concretely, this means every query that reads or writes a caller scoped resource takes the caller's identity (and the trusted scopes derived from it, org ID, role, ownership) as a mandatory input to the query itself, not as a side channel check performed before the query runs. The policy function from Lesson 3 doesn't just return true/false for the route to act on, it also produces the filter that the query planner uses to constrain which rows are even eligible to be returned.

The route level check asks "can you use this endpoint?"; the query layer check asks "can you see this row?", only the second question matches what an attacker actually controls (the ID in the URL).

The reason this matters more than it looks like it should: an HTTP route is a class of request, but an attacker doesn't attack the class, they attack an instance, one specific ID they typed into the URL bar. A check that only evaluates the class ("are you allowed to call this endpoint") is structurally blind to anything that varies at the instance level, which is exactly where object level authorization bugs live. The fix isn't "add more checks to the route", it's recognizing that the route is the wrong altitude for this decision, and relocating it to where the instance is actually resolved: the query.

The workflow (copy this).
Identify the trusted scope. Before writing the query, know what values are safe to filter on, callerScope.userId, callerScope.orgId, callerScope.role, all derived server side from the session/token, never from request params (see Lesson 3's policy function as the source).
Write the query with the scope baked in, not bolted on. The WHERE clause (or its ORM/query builder equivalent) includes the scope predicate as a non optional argument. If your data access function can be called without a scope, that's the bug already, design the function signature so scope is mandatory.
Never fetch then filter in application code. Don't pull the row unscoped and then check. That pattern still works today, but it's one refactor away from someone removing the if and shipping an IDOR, because the unscoped fetch is still sitting right there, one edit away from being trusted. Make the query incapable of returning the wrong row, so there's nothing dangerous left for a distracted teammate to accidentally trust.
Treat "not visible" and "does not exist" identically at the boundary. A scoped query that finds nothing returns the same empty/not found result whether the row doesn't exist or exists but belongs to someone else. Don't leak existence via a different error code for "found but forbidden" vs. "not found", that's an information leak in its own right (you've just told an attacker the ID is valid).
Push the pattern through every access path, not just the primary handler. Repository/DAO functions, admin tooling, background jobs, export scripts, GraphQL resolvers, anywhere a row can be read or written, the scope predicate travels with it. This is the actual payoff: you're not securing one route, you're securing a function that every route calls.
Verify with a probe test per resource type. For each caller scoped table, write a test: create two orgs/users, seed a row under org A, authenticate as org B, call the data access function with org A's row ID, assert nothing comes back. This is cheap, mechanical, and catches the exact bug class this lesson exists to prevent.

One scoped query collapses "forbidden" and "doesn't exist" into the same safe outcome, there's no branch where an attacker learns which one it was.

Produce the artifact.

Take one caller scoped resource in your own codebase (or a representative example if you're studying, not shipping) and do this:
Find the current read path, the function that fetches a single row by ID for that resource.
Write down, in one sentence, what scope should constrain it (owner only? org only? role gated within org?).
Rewrite the function signature so the scope value is a required parameter, not optional, not defaulted, not derivable from a global.
Rewrite the query so the scope is part of the WHERE/filter, not a post fetch if check.
Write the two org probe test described in step 6 above and run it against both the old and new version of the function, so you have concrete evidence of what changed.

You now have a small, reviewable diff that demonstrates the pattern: a scope mandatory signature, a scope bearing query, and a test that fails on the old code and passes on the new. That diff is the artifact, it's the thing you'd point to in a PR description that says "moved this authorization check from the route to the query layer."

Pitfalls.
Common misconception: "I already check permissions in the route before calling the repository, so the repository doesn't also need to check." This is the fetch then filter trap from a different angle, it only holds as long as every single caller of that repository function remembers to check first. New route, new script, new background job, someone refactoring six months from now: all of them either have to remember and re implement the same check, or they inherit a hole. Query layer scoping means the safety travels with the function, not with its callers' discipline.
Optional scope parameters. If lets you call it without an org, someone eventually will, usually from an internal script that "obviously" doesn't need scoping, until it's copy pasted into something that does.
ORMs that make "just fetch by ID" the path of least resistance. is one line; is two. That extra friction is exactly where regressions creep in during a refactor under deadline pressure. Consider wrapping the unscoped finder so it's simply not callable for caller scoped tables, make the safe path the only path, not just the recommended one.
Different error codes for "not found" vs. "not yours." Returning 404 for missing rows but 403 for rows that exist but aren't yours tells an attacker the ID space is valid, which is a genuine (if smaller) information leak. Prefer identical 404s for both.
Scoping the list endpoint but not the detail endpoint. Teams often remember to scope (the list) because it's obviously multi tenant, but forget because "well, they'd need to guess a valid ID first", which is precisely the IDOR assumption that doesn't hold up.
Trusting a client supplied scope value. If orgId ever comes from a request body, query param, or hidden form field instead of from the session/token, the entire pattern collapses, the attacker just supplies their own scope. Scope must be derived server side, every time (this is the deny by default discipline from Lesson 2, applied at the query boundary).
Joins that widen scope silently. A scoped query on the primary table can still leak if a join pulls in a related table that isn't independently scoped, e.g., invoice is org scoped but the join to line items isn't, and line items happen to be globally unique IDs without an org check of their own.

Terms used.
Query layer / data access layer, the code that actually talks to the database (a repository function, DAO, ORM call, or raw query) as distinct from the route/controller that receives the HTTP request.
IDOR (Insecure/Broken Direct Object Reference), reading or modifying a resource by supplying its identifier directly, when the system doesn't verify the caller is entitled to that specific instance. Covered in depth in Lesson 5.
Scope predicate, the filter condition (e.g., ) that constrains a query to only the rows a given caller is entitled to see.
Fetch then filter, the anti pattern of retrieving a row unscoped and checking entitlement in application code afterward, instead of constraining the query itself.
Trusted server state, values like session derived userId or orgId that the server itself computed and can trust, as opposed to values submitted by the client, which cannot be trusted as authorization inputs.

Going deeper.
If your ORM supports it, look into row level security (RLS) at the database level (e.g., PostgreSQL RLS policies) as a defense in depth backstop, it enforces scoping even if application code forgets, at the cost of another place the policy has to live. Whether that's worth the duplication is a real tradeoff, not a slam dunk; see the table below.
Look at how your framework's ORM handles default scopes or global query scopes (many ORMs, e.g., Laravel's Eloquent, some Rails patterns, support attaching a scope to every query against a model automatically). These can turn "developer must remember to scope" into "scoping is structurally the default," which is a strictly stronger guarantee, but verify the escape hatches (raw queries, calls) are also audited.
Read up on multi tenancy data isolation strategies (shared table + tenant column vs. schema per tenant vs. database per tenant), query layer scoping is the shared table approach, and it's the cheapest to operate but leans hardest on this lesson's discipline being applied consistently.

Check yourself.
Why does checking authorization at the route level fail to prevent IDOR, even when the check is real and correctly implemented?
What's wrong with this pattern?
Why should a scoped query return the same "not found" response whether the row doesn't exist or exists under a different scope?
Name two places in a codebase besides the "main" API route that also need query layer scoping, and explain why they're easy to forget.

Answers
Route level checks evaluate a class of request ("can this user call this endpoint at all") but the attacker controls an instance (the specific ID in the URL/body). The route check passes for legitimate users regardless of which row they're asking for, so it never evaluates the one thing that actually varies per attack: which row.
The fetch is unscoped, the dangerous, all rows reachable query still exists in the code. The if check works today, but it's one accidental deletion, refactor, or copy paste without the check away from becoming an IDOR. It also does unnecessary work (fetches a row it may then discard) and, if not careful, can leak timing or error detail differences between "not found" and "forbidden."
Returning a different response (e.g., a distinct 403 vs. 404) for "exists but not yours" tells an attacker the ID they guessed is valid, narrowing their search space, an information leak that helps enumerate real resource IDs even without ever seeing their contents.
Background jobs/cron scripts, CSV/data export endpoints, admin tooling, GraphQL resolvers, and internal scripts written for one off debugging. They're easy to forget because they're written under the assumption "this only runs for me/an admin/internally," which quietly erodes as the codebase grows and more people touch these paths without the same scrutiny as the primary user facing route.

TL;DR.
Route level authorization answers "can you use this endpoint?", it's structurally blind to IDOR, which lives at the level of "can you see this row?"
Query layer authorization bakes the scope predicate (org, owner, role) directly into the WHERE clause of the data access query, not into an if check after an unscoped fetch.
Fetch then filter is a trap: the unscoped, dangerous query still exists in the code, one edit away from being trusted by a future caller.
Make scope a required parameter on data access functions, never optional, never client supplied, always derived from trusted server state (session/token).
Return identical "not found" responses whether a row doesn't exist or exists outside the caller's scope, don't leak which one it was.
Scoping the query, not the route, means every caller of that function, new routes, scripts, jobs, exports, inherits the guarantee automatically.
Watch for scope widening joins: a scoped primary table can still leak through an unscoped related table.
Verify with a two tenant probe test: seed a row under org A, query as org B, assert nothing returns.


Part 9. Idor Broken Object Authorization.

IDOR & Broken Object Level Authorization.
The most common real world authz bug is one changed number in a URL, and query layer scoping kills it by construction, not by remembering to check.

Tier: 5/10 IDOR & Broken Object Level Authorization Lesson handle:

Intuition.

You're logged into an app, looking at your invoice. The URL says. Out of idle curiosity you change it to. The page loads. It's someone else's invoice, their name, their amount, their bank details.

Nobody hacked anything. No password was cracked, no token was forged, no clever exploit was written. You just changed a number and the server handed over data that belonged to a different person. That's an IDOR: Insecure Direct Object Reference. It's on the OWASP Top 10 essentially every year it's published, under the broader name "Broken Object Level Authorization" (BOLA), and it keeps showing up because the code that causes it looks completely innocent:

Read that again. requireLogin passed, the user is authenticated. The query succeeded, the invoice exists. Every individual line did exactly what it was written to do. The bug is what's missing: nothing anywhere asked "does this invoice belong to this user?" The code proves you're someone. It never proves you're allowed to see this particular something.

This lesson is the payoff of Lesson 4 (Check at the Query Layer). There you learned to move the permission check from the route into the data fetching call. Here you'll see exactly which vulnerability that move eliminates, why route level and object level checks are different categories of check that people conflate, and how to close the gap so it can't reopen when someone adds a new endpoint at 5pm on a Friday.

What's actually happening.

Authorization actually happens at two different granularities, and IDOR lives in the gap between them.

Authentication answers "who are you?" Function level (or route level) authorization answers "are you allowed to hit this endpoint at all?", e.g., is your role permitted to call. Object level authorization answers a third, narrower question: "are you allowed to touch this specific row?" IDOR is what happens when a system implements the first two and silently skips the third.

The reason this bug is so common isn't carelessness, it's that the first two checks feel like they cover everything. requireLogin runs. Maybe there's even a guard. The developer's mental model says "authorization: done" and moves on. But neither of those checks looked at the in the URL. The is attacker controlled input, exactly like a form field, and it goes straight into a database lookup with nothing standing between the request and the row.

Contrast the vulnerable handler with the fixed one:

The fix is one extra clause. That's the whole vulnerability class, and it's also why it's so persistently underestimated: the patch is tiny, but remembering to write it on every single object fetching endpoint, forever, across every developer who ever touches the codebase is the part that doesn't scale. That's a process failure wearing a technical costume, and it's why Lesson 4's architectural move, scoping at the query layer instead of trusting each route handler to remember, is the actual fix, not a patch.

Two structural points sharpen this:

IDOR isn't only about "read." It applies to any operation keyed by an ID the client supplies: (read someone else's), (edit someone else's), (delete someone else's), (attach a comment to a record you don't own). Same missing clause, four different blast radii. Write and delete variants are worse than read variants because they're not just disclosure, they're tampering or destruction of someone else's data.

IDOR isn't only about sequential integer IDs. "Insecure direct object reference" is a broader name than the classic "increment the number" demo suggests. If the identifier is a UUID, sequential IDs won't help an attacker guess valid values by counting, but if they get any valid ID belonging to another tenant (leaked in a support ticket, visible in a shared Slack channel, harvested from another API response, found in a JS bundle) and the endpoint doesn't check ownership, it's exploitable exactly the same way. UUIDs raise the cost of finding a target ID; they do nothing to fix the authorization gap. Don't let "we use UUIDs" become a substitute for actually scoping the query, that's security through obscurity wearing a randomness costume.

Route level checks answer "can you call this endpoint"; only a separate object level check answers "can you touch this row", skip it and the row leaks regardless of role.
Common misconception: "We already have requireLogin / requireRole middleware on this route, so it's protected." Route level and object level authorization are different checks. Middleware that gates which endpoints a role may call says nothing about which rows within that endpoint a specific request may touch. You need both, and having one does not imply the other, this is precisely the gap IDOR lives in.

The workflow (copy this).

A repeatable way to find and close IDOR gaps, whether you're auditing existing code or writing new endpoints.
Inventory every endpoint that takes an ID from the client, path params, query strings, and body fields. Anywhere a client supplied identifier selects a specific row is a candidate.
For each one, ask: what scopes this row to this caller? Not "is the user logged in", that's Lesson 2. Not "is the user's role allowed to call this route", that's function level. Specifically: what code, right now, ties this row to this caller's identity?
If the answer is "nothing" or "a check happens after the fetch, sometimes", that's the gap. Note it.
Close the gap at the query, not with a follow up if. Don't fetch then check  as your only line of defense, it works, but it's exactly the pattern that gets forgotten on the next endpoint, and it fetches (and briefly holds in memory) data the caller was never entitled to see. Prefer folding ownership straight into the query's WHERE clause per Lesson 4, so a mismatched row simply isn't in the result set. Treat "found nothing" and "found something you don't own" identically, both return 404, never a distinguishing 403 (see Pitfalls, and see Lesson 4 for the query layer mechanics in depth).
Write the negative test before you trust the fix. Two authenticated users, two rows, cross the streams: user A requests user B's resource ID and must get a 404. This is the single highest value authz test you can write, and Lesson 9 builds a whole adversarial suite around this shape.
Repeat for every relation the object touches, not just its direct owner column, see the multi hop pitfall below.

Ownership travels with the query itself, so a mismatched ID returns nothing to check, there's no code path where the wrong row makes it into a response.

Produce the artifact.

Take one real object fetching endpoint from your own codebase (or the invoice example if you don't have one handy) and produce two things:

1. An IDOR audit table for every ID taking endpoint you inventoried in step 1:

2. A before/after diff for the worst row in that table, the vulnerable handler, the scoped query fix, and the cross user negative test that proves it:

That table plus that diff is the artifact: proof you found the gap systematically rather than by having someone stumble on it in production.

Pitfalls.
Fetch then check instead of scope in query. works today, but it's an easy line to omit on the next endpoint, and it briefly loads a row into memory that the caller had no right to see (worse for large or sensitive payloads). Prefer putting ownership in the query per Lesson 4, then there's no separate step to forget.
404 vs 403 leaks existence. If you return 403 for "exists but not yours" and 404 for "doesn't exist," an attacker can binary search your ID space to learn which IDs are real even though every request is blocked. Return 404 for both cases, the query scoped approach does this for free, because a mismatched owner and a nonexistent row both come back as zero results.
Multi hop / indirect ownership. Direct ownership (invoice.userId) is the easy case. IDOR also hides in nested resources: might correctly scope the project to the caller's org but forget that taskId also needs to belong to projectId, swap in a valid task ID from a different project and it may still resolve. Every ID in the path needs to be checked against every other ID in the path, not just against the caller.
Bulk/list endpoints filtered client side. where the server trusts the userId query param instead of deriving it from the session is IDOR wearing a filter's clothing, the client is telling the server whose data to return. Always derive scope from authenticated session state, never from a client supplied parameter that happens to have the right name.
IDs leaking through side channels. Even a perfectly scoped endpoint doesn't help if valid IDs are exposed elsewhere the check doesn't apply, verbose error messages, sequential IDs visible in another user's shared links, autoincrement values guessable from response timing. This doesn't cause IDOR by itself, but it's what turns a theoretical gap into a practically exploitable one, so don't dismiss "our IDs are hard to guess" as sufficient, Lesson 4 territory is the fix regardless of guessability.
Trusting a prior check in the same request too far. Middleware verified the user belongs to org 42. The handler then does assuming "well, they're in the org, so whatever they're allowed to reach is fine", but that only holds if docId is also scoped to org 42 in the query. An org check is not a document check; compose them (this is Lesson 6's subject, previewed here).

Terms used.
IDOR (Insecure Direct Object Reference): a vulnerability where an application exposes a direct reference to an internal object (a row ID, a file path) and lets a client access it by changing that reference, without verifying the caller is entitled to that specific object.
BOLA (Broken Object Level Authorization): the OWASP API Security naming for the same class of bug, used interchangeably with IDOR, with BOLA the more common term in API specific writeups.
Object level authorization: the check that a specific caller may act on a specific record, distinct from function level authorization (may this caller call this endpoint at all).
Scoped query: a database query whose WHERE clause includes the caller's identity (or org, or role derived condition) as a required condition, so unauthorized rows are excluded from the result set rather than filtered afterward.
Fetch then check: an anti pattern where a record is retrieved unconditionally and ownership is verified in application code afterward, rather than being encoded into the query itself.

Going deeper.
OWASP's API Security Top 10 lists Broken Object Level Authorization as its number 1 category most years, worth reading their own writeup for the range of real world variants beyond simple sequential IDs (nested resources, GraphQL field level object references, batch endpoints).
Lesson 4 (Check at the Query Layer) is the direct prerequisite: it's the general architectural move; this lesson is the specific vulnerability that move is designed to close.
Lesson 6 (Composing Scopes) generalizes the "org check isn't a document check" pitfall above into a full framework for combining role scoped, org scoped, and resource scoped conditions correctly.
Lesson 9 (Testing Authorization) turns the single negative test in this lesson's artifact into a full subject no resource no action adversarial matrix.
The companion authorization models guide (cross linked from this guide's brief) covers how permission models like RBAC/ABAC decide who owns what; this lesson assumes an ownership model already exists and focuses purely on the mechanics of enforcing it per request.

Check yourself.

Q1: A route has middleware and nothing else before the database call. Is this endpoint protected against IDOR? Why or why not?

No. Role middleware is function level authorization, it confirms the caller's role may hit this endpoint at all. It says nothing about which specific row a given request may touch. IDOR requires a separate object level check (or a query scoped to the caller's identity) in addition to the role check.

Q2: Why does returning 403 for "exists but not yours" and 404 for "doesn't exist" create a problem, even if both responses correctly block the request?

It leaks which IDs are real. An attacker who gets a distinguishable response for "real object, not yours" versus "nonexistent object" can enumerate your ID space by observing which IDs return 403 versus 404, even though every single request was correctly denied access to the data itself.

Q3: Why doesn't switching from sequential integer IDs to UUIDs fix IDOR?

UUIDs make IDs hard to guess by counting, but they don't add any authorization check. If a valid UUID for another user's or tenant's object leaks through any channel (a shared link, a support ticket, another API response, a JS bundle), an endpoint that doesn't scope its query to the caller is exactly as exploitable as it would be with sequential IDs. UUIDs raise the cost of finding a target; they don't close the authorization gap.

Q4: A endpoint correctly checks that projectId belongs to the caller's org. Is that sufficient?

No, this is the multi hop pitfall. The endpoint also needs to verify that taskId actually belongs to projectId. Without that second condition, a caller could supply a valid projectId they own alongside a taskId that belongs to a different project, and the task might still resolve if the query only filters on the project relationship, not the task to project relationship.

Q5: What's the difference between "fetch then check" and "scope in query," and why does this lesson prefer the latter?

Fetch then check retrieves the record unconditionally, then verifies ownership in a follow up if statement in application code. Scope in query folds the ownership condition directly into the database query's WHERE clause, so an unauthorized row is never returned in the first place. Scope in query is preferred because it can't be silently omitted on a future endpoint the way a follow up check can, and it avoids briefly loading data into memory that the caller isn't entitled to see.

TL;DR.
IDOR / BOLA: the most common real world authz bug, a request succeeds because it's authenticated and hits an allowed endpoint, but nobody checked whether this specific row belongs to this specific caller.
Route level authorization ("can you call this endpoint") and object level authorization ("can you touch this row") are different checks, having one does not imply the other.
Applies to any client supplied ID: path params, query strings, body fields, and to write/delete, not just read.
UUIDs raise the cost of guessing an ID; they do not add an authorization check. Don't confuse obscurity for enforcement.
Fix: scope the query itself to the caller's identity (Lesson 4), don't fetch then check as your only defense.
Return 404 uniformly for "doesn't exist" and "exists but not yours", a distinguishable 403 leaks which IDs are real.
Check every ID in a nested path against every other ID in that path, not just the outermost one against the caller.
The audit workflow: inventory ID taking endpoints ask what scopes each row to the caller close gaps at the query write the cross user negative test.
The one test that matters most: user A requests user B's resource by ID and gets 404.


Part 10. Composing Scopes.

Composing Scopes: Role, Org, Resource.
A real permission decision is never one check, it's the AND of role, org, and resource scopes, each pulled from state the server trusts.

Tier: 6/10 Composing Scopes: Role, Org, Resource Lesson handle:

Intuition.

Picture a support agent named Priya at a company that sells project management software to other companies. Priya works support tickets. Can she open the ticket at?

The honest answer is "it depends on at least three separate things," and none of them alone is sufficient:
Role scope, is "support agent" even a role that's allowed to view tickets at all? (A billing only role wouldn't be.)
Org scope, does ticket 4821 belong to a customer org Priya's team is assigned to? Support agents at a multi tenant SaaS company usually can't see every customer's tickets, just the ones in their queue.
Resource scope, is this ticket specifically excluded for some reason, flagged confidential, escalated to a different team, owned by a customer who opted out of third party support access?

Every one of those has to hold. If Priya's role allows ticket access, and she's on the right org's support rotation, but the specific ticket is flagged confidential, she still can't open it. One "no" among three "yes"es is still a "no."

This is the shape of almost every real authorization decision past a toy app: it is not "does this user have permission," singular. It's an AND of independent scopes, each answering a narrower question, each pulling from data the server itself trusts, not from anything the client asserted.

The previous lesson taught you to push authorization into the query layer so a query only returns rows the caller may see. This lesson teaches you what goes into that filter when the filter needs to reason about more than one axis of "who is this and what do they touch."

What's actually happening.

Go back to lesson 3's policy function. In its simplest form it might have looked like:

That's the right shape, but it hides a trap: it's tempting to implement can as a single flat lookup, "does this user's role include this action", and stop there. That works for toy apps with one tenant and no resource level nuance. It breaks the moment you have:
Multi tenancy. Users belong to an org (or team, or workspace), and most resources belong to exactly one org. A user with the "editor" role should never edit another org's documents just because their role token says "editor", role is necessary, not sufficient.
Resource level exceptions. Individual documents get shared outside the default org boundary, marked private within a team, locked by an admin, or assigned to a specific owner who has extra rights over it. Role and org get you to "probably," resource level facts get you to "actually."
Multiple roles or role hierarchies. A user might be an org admin in one workspace and a plain member in another. "What's my role" isn't even a single fact, it's a fact scoped to an org.

The fix is to stop treating "permission" as one boolean and start treating it as a composition of independently checkable scopes, each of which narrows the space of allowed resources, and the actual decision is their intersection.

Each scope is a separate no vote; any one veto denies the whole request, and all three must pass to reach allow.

Why three separate checks instead of one combined query? Two reasons, and both matter more as the system grows:
They come from different trust sources and change at different rates. Role assignments live in an identity/role table and change when someone's job changes. Org membership lives in a membership table and changes when someone joins or leaves a team. Resource level facts (owner, sharing list, lock flag) live on the resource itself and change per record, constantly. Bundling all three into one giant conditional means every time one axis's rules change, you're editing a monolith that also encodes the other two axes, and you're one careless edit away from a rule for org scope leaking into a change meant only for role scope.
They compose predictably. AND of independent checks is a shape you can test exhaustively (lesson 9 leans directly on this). A flat "one big rule per role" is not, you can't enumerate "all the ways this could go wrong" because the axes aren't separated, so a test suite can't cover them independently either.

The three scopes, concretely.

Role scope answers: is this class of user, generically, ever allowed to perform this action? It's the coarsest filter and the cheapest to check, usually a lookup against a small, mostly static table (roles permitted actions). Role scope alone is rarely sufficient, but it's a fast way to short circuit obviously denied requests before touching the database for anything more expensive.

Org scope answers: is the resource within the boundary the user is even allowed to reach? In a multi tenant system this is almost always "does resource.org id match one of the orgs this user belongs to." This is the check that prevents cross tenant data leaks, the SaaS scale version of IDOR from the last lesson, except instead of "another user's row" it's "another company's entire dataset." Get this one wrong and you don't leak one record, you leak a competitor's whole account.

Resource scope answers: given everything above already passed, does this specific resource carry any fact that changes the answer? Ownership ("only the ticket's assignee can close it"), sharing ("this doc was explicitly shared with user X outside their normal org access"), and state flags ("this record is locked/archived/under legal hold") all live here. This is the finest grained and most volatile scope, and it's the one people forget to write tests for because it feels like "just business logic" rather than "authorization."
Common misconception: "If I've already checked org scope, resource scope is redundant, the resource is already in the org, what more is there to check?" Org scope tells you the resource is reachable, not that this particular user may touch this particular resource. A doc can be in the right org and still be private to one team, locked by an admin, or owned by someone who hasn't shared it with this user. Org scope narrows the pool; resource scope decides membership within it. Skipping resource scope because org scope passed is exactly how a support agent, correctly scoped to the right customer, still ends up reading another agent's private notes on that customer's account.

Where trusted state comes from.

Every scope check above says "derived from trusted server state." That phrase is doing real work and is worth pinning down, because it's the difference between composing scopes safely and composing scopes that look safe.
Role: read from the authenticated session/token claims that the server itself issued (or a role table keyed by the authenticated user id), never from a role field the client sent in the request body.
Org: read from a membership table keyed by the authenticated user id, never from an orgId the client passed in a header or query param, unless that value is cross checked against the membership table anyway (in which case the client passed value is redundant, not authoritative).
Resource: read from the resource row itself, fetched by the server, using an id the client provided, the id is fine to take from the client (you have to, that's what "which resource" means), but every fact about that resource has to come from the database record, not from anything else the client asserted about it.

The pattern across all three: the client may say which thing it wants; it may never say what is true about who it is or what that thing is. That's the same deny by default, server is the wall principle from lesson 2, just applied per axis instead of once globally.

The workflow (copy this).
Enumerate the scopes that apply to this resource type. Not every resource needs all three. A purely personal, single tenant resource (like a user's own profile settings) might only need "is this the authenticated user's own row", that's resource scope alone. A global admin action might only need role scope. Don't add scopes speculatively; add exactly the ones the data model actually has.
Write each scope as an independent, named function that takes trusted server state and returns true/false (or, better, returns why it failed, see lesson 8 for surfacing that to the client). Resist the urge to inline them into one big conditional.
Compose with AND, and make the composition itself a named thing, not scattered if statements repeated at every call site. One function, that calls the three scope checks and ANDs them, living in the one policy module from lesson 3.
Push the composed check into the query layer (lesson 4), not just the route guard. The org scope condition in particular should usually become a clause on the query itself, not a post fetch filter, that's what makes the query return only rows the caller may see, rather than fetching everything and throwing some away after the fact.
Test each scope in isolation, then test the composition. Lesson 9 goes deep on this, but the practical habit starts here: for every resource type, write a fixture matrix that varies role, org membership, and resource ownership independently, so a bug in one axis can't hide behind a coincidentally correct result on another.

Produce the artifact.

Take one resource type from a system you're building or maintaining (or the ticket example above if you don't have one handy) and write out its scope composition explicitly. A minimal, honest version looks like this:

Notice this artifact does three things a single flat rule couldn't: it names each axis, it shows that role scope alone under specifies "which orgs," and it shows resource scope carrying a real exception (confidential tickets) that neither of the other two axes could express. That's the artifact, a written down scope table per resource type, checked into the same place your policy code lives, so the code and the documentation can't drift apart from each other.

Pitfalls.
Collapsing scopes into one giant conditional. The moment "can this user see this ticket" becomes a 40 line if with role checks, org checks, and resource checks all tangled together, nobody can safely change one axis without risking the other two. Keep them as separate named functions even when the composition is trivial.
Trusting a client supplied org id. A request that says is not evidence the user belongs to org 42, it's a request to check whether they do. This is the multi tenant version of IDOR, and it's the single most common real world breach pattern in B2B SaaS: swap the org id in a request and see if the server actually checks membership or just filters cosmetically.
Doing org scope filtering in application code after an unscoped query. followed by an in memory check of technically enforces the rule, but it means you fetched a row you had no right to fetch, and it's an easy pattern to accidentally skip in a code path that forgets the check. Put the org condition in the query itself (lesson 4's lesson, applied here).
Treating resource scope as "just business logic" that doesn't need the same rigor as role/org checks. A discount rule ("only the assigned rep can apply a discount over 20%") is authorization even if it feels like a feature requirement. If it decides who can do what to a specific record, it belongs in the policy layer and needs the same test coverage as the other scopes.
Assuming role scope alone is enough because "it worked in the demo." Single tenant demos and internal tools often don't have an org axis, so role scope only code gets written and then copy pasted into a multi tenant product where it silently drops the org check. If you're not sure whether a system is single or multi tenant today, write the org scope anyway, a no op org check (true) documents the assumption instead of hiding it.
Forgetting that "no explicit deny" isn't "allow" across a composition. Because the composition is an AND, a missing or unimplemented scope check is not neutral, if you forget to write the resource scope check entirely, the composition silently becomes role AND org, which may be far too permissive. Deny by default (lesson 2) applies per scope, too: an unimplemented scope should fail closed, not be skipped.

Terms used.
Scope, a named, independently checkable boundary on who may act on what (role, org, resource are the three covered here; some systems add others, like time of day or IP range scopes for especially sensitive actions).
Multi tenancy, an architecture where one deployed system serves multiple separate customer organizations ("tenants") whose data must never cross.
Trusted server state, data the server itself fetched or derived (session claims, database rows keyed by the authenticated identity) as opposed to values the client asserted in the request.
Composition (of checks), combining independent boolean checks, here via logical AND, into one decision.
Resource level exception, a fact recorded on a specific record (ownership, sharing, a lock flag) that overrides what role and org scope alone would suggest.

Going deeper.
Re read lesson 4 ("Check at the Query Layer") side by side with this lesson: the AND of scopes composition described here is exactly what should compile down into the WHERE clause that lesson taught you to push into the query.
Look at how your own system's role table is structured. If "role" is a single global field on the user record with no per org dimension, ask whether that's actually true of your product, most B2B products need role per org (an "admin" in workspace A being a "member" in workspace B), and that's a data modeling decision, not just a policy function decision.
The companion authorization guide's material on role based vs. attribute based access control (RBAC vs. ABAC) is the deeper theory behind why "role scope alone" under specifies real systems, resource scope is, in effect, an attribute based check layered on top of a role based one.

Check yourself.
Why is "role scope alone" usually insufficient in a multi tenant product, even if the role table is perfectly correct?

Answers:
Role scope only answers "is this class of user ever allowed to do this action, generically", it says nothing about which org's data the user may touch. A user with an "editor" role in one org has no inherent right to edit a different org's resources; that boundary is enforced by org scope, not role scope. Without org scope, a correct role check can still let a user reach another tenant's data.
A request arrives with a header. Is it safe to use that value directly in the org scope check? Why or why not?

Answers:
No. The header is client supplied and unverified, a client can set it to any value. The server must instead look up which orgs the authenticated user actually belongs to (from a trusted membership table) and check that the resource's real org id is among them. A client supplied org id can be used to know which org the user claims to be asking about, but never to establish that they belong to it.
Why should role, org, and resource scope be written as three separate functions instead of one combined conditional?

Answers:
They come from different trust sources that change at different rates (role/identity data, membership data, per record resource facts), so bundling them makes every edit to one axis risk breaking another. Separate, named functions are independently testable (you can build a fixture matrix that varies each axis on its own), independently auditable, and composable via a simple AND, which is exactly the shape a test suite and a future reader can verify.
A ticket passes role scope and org scope but is marked confidential. Should the request be allowed?

Answers:
Not necessarily, it depends on what the resource scope rule says about confidential tickets (in the worked example, only the assigned agent or an org admin may view a confidential ticket even though role and org scope passed). Because the overall decision is an AND across all three scopes, a single failing scope denies the request regardless of how the other two came out.
What does it mean for an authorization decision to "fail closed" when a scope check is missing or unimplemented, and why does it matter here specifically?

Answers:
It means that if a scope isn't implemented yet, the composed decision should default to deny rather than silently evaluating as "true" or being skipped. Because the composition is an AND of scopes, an accidentally omitted check doesn't leave the system "a little less strict", it removes an entire veto, so the effective policy becomes whatever the remaining scopes allow, which can be far more permissive than intended. This is lesson 2's deny by default principle applied at the level of each individual scope, not just the top level route.

TL;DR.
A real permission decision is rarely one check, it's typically the AND of role scope, org scope, and resource scope, each answering a narrower question than the last.
Role scope: is this class of user ever allowed to do this action, generically? Cheapest check, least sufficient alone.
Org scope: is the resource within a tenant boundary this user actually belongs to? This is the check that prevents cross tenant data leaks in multi tenant systems.
Resource scope: given the above passed, does this specific record carry an exception (ownership, sharing, a lock/confidential flag) that changes the answer?
Each scope must be derived from trusted server state, client supplied values may say which resource or org is meant, never what is true about the user's membership or the resource's facts.
Write each scope as an independent, named, testable function; compose them with AND in one policy function; push that composition into the query layer, not a post fetch filter.
A missing or unimplemented scope should fail closed, an unwritten check is not a neutral no op, it's a silent grant of everything the remaining scopes allow.
Document the composition per resource type as a written scope table, it doubles as the test fixture matrix the next lesson builds on.


Part 11. Capability Endpoints.

Capability Endpoints.
Serve the client the server's own permission answers so the frontend renders from them instead of re deriving the rules.

Tier: 7/10 Capability Endpoints Lesson handle:

Intuition.

Picture a hotel front desk instead of a keycard. Every time you want to know if you can enter the pool area, the gym, or the executive lounge, you could carry around a printed copy of the hotel's access rules and reason through them yourself ("I'm a Gold member, it's before 10pm, the gym allows Gold after 6am."). That's what most frontends do: they pull the user's role and a few flags out of a JWT or a endpoint, then run a parallel copy of the permission logic in JavaScript to decide whether to show the "Delete" button.

The keycard approach is different. You walk up to a door, tap the card, and the door itself tells you yes or no, encoded right there, already evaluated, by the same system that will also stop you at the door for real. You never reasoned about the rule. You just asked "can I?" and got an answer you could trust enough to act on.

A capability endpoint is the keycard. Instead of shipping the rules to the client and asking it to compute permissions, the server computes the permissions itself, using the exact same policy function that will enforce them later, and ships the client the answers. The UI's job shrinks to reading booleans and rendering accordingly. It never re implements "what does 'owner' mean" or "is this invoice locked once it's paid." It just asks, and trusts what it's told, because the thing telling it is the thing that will also say yes or no when the real request comes in.

This lesson is entirely about that handoff, how you shape it, what goes wrong when you skip it, and why it's the piece that finally lets the UI and the server stop being two separate brains guessing at the same answer.

What's actually happening.

By this point in the ladder you already have the load bearing piece: a single server side policy function (Lesson 3) that both your query layer filtering (Lesson 4) and your route level enforcement consult before doing anything. That policy function takes a subject, a resource, and an action, and returns allow or deny, composed from role, org, and resource scopes (Lesson 6).

The problem this lesson solves is narrower but extremely common: the UI still needs to know things before it makes a request. Should the "Delete" button even render? Should the "Invite teammate" menu item be greyed out? Should the invoice's amount field be editable, or read only because it's already been paid? None of that can wait for a failed request to come back with a 403, that's a broken user experience, not a security control. The UI needs foreknowledge, and until now, the only way teams have known how to give it that foreknowledge is to teach it the rules.

Teaching the UI the rules is the mistake. The moment permission logic exists in two places, a policy function on the server and an scattered through React components, you have recreated the Two Place Problem (Lesson 1) one layer up. The server and the UI can drift, and they will drift, because someone will add a new role, or a new resource state, or a new org level override, and update it in one place and forget the other.

The fix is structural, not disciplinary. You don't solve drift by writing better comments or code review checklists that say "remember to update both places." You solve it by making it impossible for the second place to exist: the UI is not allowed to have permission logic. Its only legal move is to call an endpoint that runs the real policy function against the real subject and the real resource, and read off the result.

There are two shapes this takes in practice, and most real systems use both:

1. Per resource capabilities, attached to the resource payload. When the server returns an invoice, a document, or a project, it doesn't just return the data, it returns a permissions (or capabilities, or actions) object alongside it, computed by calling the policy function once per relevant action for that specific resource and the current subject.

The UI renders the amount field as read only because canEdit is false, not because it independently figured out that paid invoices are locked. If the business rule for "when can an invoice be edited" changes next month, it changes in one function, and every client, web, mobile, an internal admin tool, picks it up automatically the next time it fetches the resource. No client redeploy required to fix a stale permission check.

2. Bulk/global capability endpoints, for chrome that isn't tied to one resource. Some UI decisions aren't about a specific record, "should the top nav show a Billing tab," "should this org's admin see the 'Invite user' button at all", regardless of which project or document is currently open. These are usually served by one endpoint, hit once per session or once per navigation, that evaluates a fixed set of "can this subject do X anywhere in this org" questions.

Both shapes share the same non negotiable property: every value in that JSON came from calling the same policy function that route handlers and query filters call. A capability endpoint is not a second opinion. It is the first opinion, published early, so the UI doesn't have to guess.

The capability shown to the UI and the check enforced on the write are two calls to one function, never two implementations of one rule.

Notice the last two steps deliberately: the UI also tried to send an edit request and got a 403. That's not a bug in the diagram, that's the point of Lesson 2 showing up again here. Capability endpoints are a UX convenience layered on top of deny by default enforcement, never a replacement for it. A capability endpoint that isn't backed by the same enforced check at write time is just a fancier way to leak information: it tells an attacker exactly which doors are locked, without your server insisting on the lock. Capability endpoints answer "should I show this," never "should I allow this." Those are different questions, and only the write path answers the second one for real.

The workflow (copy this).
Start from the policy function you already have. If Lesson 3 didn't leave you with returning allow/deny, stop and build that first, a capability endpoint with no real policy behind it is just a second place to define permissions, which is the exact bug this lesson exists to prevent.
Enumerate the actions the UI actually needs to gate. Don't expose every action your policy function supports, expose the ones that change what renders. Walk your UI screen by screen: which buttons, fields, and nav items need to conditionally show, hide, enable, or disable? That list is your capability set for that screen or resource type. Resist the urge to make it exhaustive "just in case", every extra capability is a call to can on every request, and an extra field for the client to trust correctly.
Decide per resource vs. global for each capability. If the answer depends on the specific record (this invoice, this document), attach it to that resource's response. If it's org wide or account wide and doesn't vary per record, put it on a style endpoint fetched once per session.
Compute capabilities by calling the real policy function, not a shortcut. The implementation of a capabilities block should look like this, a thin loop over actions, each one a real call:

The temptation is to write a faster, "smarter" version that special cases the common outcomes to avoid a handful of function calls. Don't. The whole value of this pattern is that every boolean traces to one function; a "faster" reimplementation is a second policy in a trench coat.
Attach capabilities to every response that represents a resource the UI acts on, and serve global capabilities from a dedicated endpoint the client fetches on login/session start and re fetches when role or org membership could plausibly have changed (e.g., after accepting an invite, after an admin changes your role).
Enforce independently at every mutating route, using the identical can calls, so a stale or tampered capability payload can never grant more than the server itself would allow. The capability response is advisory to the UI; the enforcement check is authoritative. Never let a client supplied capability value (e.g., a echoed back in a form submission) substitute for a fresh server side check.
Test that the capability values and the enforcement outcomes cannot disagree, this is set up here and paid off fully in Lesson 8, but start now: for each capability, assert that when it's false, the corresponding write returns 403, and when it's true, the write succeeds (subject to input validity).
Keep the UI dumb. Grep your frontend for role checks, permission arrays, or hand rolled if chains that decide what to show based on anything other than a capability field from the server. Every one you find is a place drift can creep back in.

Produce the artifact.

Take one resource type from your own project (or a plausible one, "Project," "Invoice," "Document," whatever fits) and produce:
A capabilities block definition, the actual list of boolean fields you'd attach to that resource's API response, each one named for a real UI decision (canEdit, canArchive, canInviteCollaborator, etc.). For each field, write one sentence naming the exact policy rule it reflects (e.g., "canRefund is true only when and the subject has the finance role in the invoice's org").
The function that computes it, written as real code, calling a can function you can leave as a stub signature, the point is the shape, not reimplementing Lesson 3's whole policy.
One paragraph describing where in your UI this block gets consumed, and naming at least one piece of frontend logic it replaces (a role check, an ownership comparison, a status based if) that you are deleting because the capability field now carries that decision.

If you don't have a project handy, do this exercise against a "Document" resource in a shared docs app: owner, editors, viewers, org admin override, and a locked state that blocks edits regardless of role. That's enough real complexity to make the exercise non trivial without inventing anything you can't justify.

Pitfalls.
Common misconception: "Capability endpoints are a caching layer for permissions, so I can compute them less often than the real checks." No, they are computed by the real checks, every time, for the resources and actions they cover. What you cache (carefully, with short TTLs and invalidation on role/org change) is the result, not a divergent shortcut. If you ever find yourself writing a second, faster function to "approximate" what the policy function would say, you've reintroduced the Two Place Problem with extra steps.
Treating the capability response as authorization. The single most dangerous mistake: a client that saw sends an edit request, and a lazy route handler skips its own check because "the capability already said yes." Capabilities are UI hints computed at read time; the resource can change state (get paid, get archived, get reassigned) between the read and the write. Every mutating route must call can again, independently, at request time.
Trusting client echoed capabilities. Never accept a canEdit field sent back from the client in a request body as evidence of anything. It's advisory data you handed out; treat it with the same suspicion as any other client input. The server side check must be re derived from server side state, not from what the client claims it was told.
Over fetching capabilities the UI doesn't use. A capabilities block with forty fields, most unused, both bloats every response and signals to future developers that "add a field here" is the default move for any new gate, encouraging the exact permission sprawl you're trying to avoid. Keep the list matched to real UI decisions; delete fields when the UI stops using them.
Computing capabilities with a shortcut that skips scopes. A common shortcut bug: computing canEdit from role alone ("editors can always edit") and forgetting the resource scope or org scope composition from Lesson 6 (a locked document, a cross org resource). If your policy function composes role no org no resource, your capability computation must call the whole composed function, not a role only fast path.
Global capabilities that go stale mid session. If a user's role changes (demoted, org switched, invite revoked) while they have a tab open, a capabilities payload fetched at login can be wrong for the rest of the session. This isn't a security hole, the enforcement check will still catch it, but it's a bad UX bug (buttons that look enabled but 403 on click) that erodes trust in the capability system. Re fetch capabilities on events that can invalidate them, not just once at login.
Capabilities that leak existence. Returning alongside a full resource body (name, amount, other fields) defeats the point, if the subject shouldn't see the resource, the response shouldn't include its data at all; that's a query layer job (Lesson 4), not something a capability flag patches over after the fact.

Terms used.
Capability endpoint, an API response (or block within one) that returns the server's already computed permission answers for a subject, expressed as named booleans or an actions list, so the client doesn't re derive them.
Policy function, the single server side function  that is the one source of truth for every permission decision; see Lesson 3.
Advisory vs. authoritative, a capability response is advisory (a hint for rendering); the enforcement check on the actual write is authoritative (the real gate). Confusing the two is the core pitfall of this lesson.
Capability drift, the state where a capability shown to the UI and the outcome of the real enforcement check disagree, because they were computed by different logic. The subject of Lesson 8.
Resource scoped capability, a permission answer tied to one specific record (canEdit on invoice number 482), delivered attached to that resource's response.
Global capability, a permission answer that doesn't vary per record (canInviteUsers for this org), delivered from a session level endpoint.

Going deeper.
Compare this pattern to how OAuth scopes work at the token level: a scope like is itself a coarse, pre computed capability baked into a token, checked by the resource server on every request rather than re derived from first principles each time. Capability endpoints are the same idea applied at the UI layer instead of the token layer, pre computed answers, re verified where it matters.
Look at how your framework or API style already half supports this: GraphQL schemas often carry per field or per type resolvers that are a natural place to compute capabilities alongside data; REST APIs following HATEOAS conventions attach available "actions" or "links" to a resource for a closely related reason, telling the client what it may legally do next, rather than making it guess from out of band knowledge of the state machine.
If your system has heavily nested UI (a document with sections, each independently permissioned), think about whether capabilities should be computed per node or inherited, and where that boundary lives, this is the same role/org/resource composition question from Lesson 6, just applied recursively.
The next lesson (8, Killing Policy Drift) is the direct sequel: it takes the "same policy function" claim this lesson makes and shows how to prove it holds under CI, not just under code review.

Check yourself.
Why is it wrong to say a capability endpoint is "a cache of permissions"? What's the difference between caching a result and computing a shortcut?
A code review shows this handler. What's wrong with it, and what should replace req.body.canEdit?
Give one concrete example of a UI decision that belongs on a resource scoped capability (attached to the resource response) versus one that belongs on a global capability endpoint, and explain why swapping them would be a mistake.
A capabilities block returns but the same response includes the resource's full field data. What's broken, and which earlier lesson's mechanism should have prevented the data from ever being in the response?
Your policy function composes role no org no resource scope (Lesson 6). Someone writes buildCapabilities using only the user's role, as a "quick win" for performance. What specific class of bug does this introduce, and how would you catch it in a test?

Answers
A cache stores the output of the real computation and serves it again cheaply, invalidated when the underlying state changes. A shortcut recomputes the answer with different, usually simpler, logic, which means it can diverge from the real policy function whenever the two aren't kept in perfect sync. Capability endpoints must always be backed by real calls to the policy function; only the result of those calls may be cached, not the logic.
Trusting a client supplied canEdit boolean as authorization. A client can send any value it wants in a request body, so this line lets an attacker bypass authorization entirely by setting on the request. It should be replaced with a fresh server side call, re deriving the answer from trusted server state at request time.
Resource scoped: "can this user refund this specific invoice", depends on that invoice's status and org, so it belongs on the invoice response. Global: "can this user see the Billing tab in the nav at all", doesn't depend on any one record, so it belongs on. Swapping them would mean either re fetching a whole resource just to know whether to show global nav chrome (wasteful, and wrong if no resource is loaded yet), or trying to cram per record nuance into a single global flag that can't express "yes for invoice A, no for invoice B."
The response leaks the existence and content of a resource the subject isn't authorized to view, the capability flag says no, but the data is already there for anyone reading the response, capability check or not. This is a query layer failure: Lesson 4's mechanism (scoping the query itself so unauthorized rows are never fetched or returned) should have prevented the resource from appearing in the response at all; a capability flag is not a substitute for that filtering.
It introduces exactly the class of bug Lesson 6 exists to prevent: a role only capability check ignores org scope and resource scope composition, so it will report for a role that should be blocked by, say, a locked resource state or an org boundary, capability drift between what's shown and what the real (fully composed) policy function would allow on write. Catch it with a test matrix that varies role, org, and resource state independently and asserts the capability value matches can's real output for every combination, not just the role dimension.

TL;DR.
A capability endpoint returns the server's already computed permission answers (canEdit, canDelete.) so the UI reads booleans instead of re deriving rules.
Every capability value must come from calling the real policy function (Lesson 3), never a faster, parallel reimplementation.
Two shapes: resource scoped capabilities attached to a resource's response, and global capabilities from a session level endpoint.
Capabilities are advisory (for rendering); enforcement checks at write time are authoritative and must run independently, every time.
Never trust a client echoed capability value as proof of authorization on a write.
Keep the capability set matched to real UI decisions, don't expose every action your policy supports "just in case."
A capability of false alongside full resource data in the same response is a query layer bug (Lesson 4), not something the flag fixes.
Capability computation must call the fully composed policy (role no org no resource, Lesson 6), not a role only shortcut.
Re fetch global capabilities on events that can invalidate them (role change, org switch), not just once at login.
This lesson sets up Lesson 8: proving, not just hoping, that the capability path and the enforcement path can never disagree.


Part 12. Killing Policy Drift.

Killing Policy Drift.
The enforcement path and the capability path can never disagree if, and only if, both are function calls into the same policy.

Tier: 8/10 Killing Policy Drift Lesson handle:

Intuition.

Picture two clocks on the same wall, both wound by hand. For a while they agree. Then one gets bumped, or wound a little enthusiastically, and now it's three minutes fast. Nobody notices until someone shows up early to a meeting that already ended.

That's what happens when "can the UI show this button" and "can the server let this request through" are two separate pieces of logic instead of one. They start in sync because whoever wrote them was thinking about the same feature at the same time. Then six months later someone adds a role, or a new resource type, or a "just for now" exception, and they touch one clock and not the other. The bug that results is almost never loud. It's quiet: a button that shows for someone who can't actually use it (annoying, a support ticket), or worse, a button that's hidden but the underlying request still succeeds if you know the URL (a security hole, and an audit finding).

Lesson 3 established the fix in principle: one policy function that both sides call. This lesson is about proving it, not "we designed it to be one policy," but "we can point to a test that would fail the day someone tries to make it two policies again." Designing for an invariant and defending an invariant are different jobs. This lesson is the second one.

What's actually happening.

Drift is not a bug in either path. Each path can be perfectly correct in isolation and you still get drift, because "correct" was defined twice, by two people (or by the same person on two different days), against two different mental models of the rules.

Concretely, drift shows up in a codebase as duplicated predicates, the same boolean question about "can this actor do this thing to this resource" answered in more than one place:

Read those twice. They agree today. But they're two independent expressions of the same rule, written with different operators ( vs, vs the negated ), sitting in different files, probably touched by different people at different times. There is nothing in the code that forces them to keep agreeing. The compiler doesn't know they're supposed to be the same statement, it just sees two functions that happen to return the same thing for the inputs someone thought to test.

Now a product manager asks for a new rule: editors assigned to a post's team can also edit it, not just the author. Someone opens assertCanEditPost, adds the team check, ships it, tests pass because the test suite calls the mutation directly. Nobody opened canEditPost. The UI still hides the edit button from team editors. That's the soft failure, annoying, discoverable, cheap to fix once someone complains.

The dangerous direction is the reverse: someone updates canEditPost to loosen a rule (maybe for a demo, maybe because they misread the ticket) and doesn't touch assertCanEditPost. Nothing breaks. No test fails, because there was never a test asserting the two functions had to move together, only tests that each function does the right thing according to itself. The UI shows a button, the button works, and everyone moves on. The forgotten twin was the enforcement path, and it just quietly got more permissive without anyone deciding that on purpose. This is drift as a security bug, and it's the kind that survives code review because the diff looks small and reasonable in isolation.

The one policy design from Lesson 3 removes the possibility of writing two predicates, by making there be only one function to import. But "we removed the possibility" is a claim about architecture, and claims about architecture rot the moment someone under deadline pressure adds a second call site "just this once, I'll refactor later." Killing drift means adding a mechanical backstop that doesn't rely on everyone remembering the architecture, a test, a lint rule, or a runtime check that fails loudly if a second predicate for the same decision ever gets written.

Takeaway: drift isn't a bug you catch in review, it's the structural default whenever two call sites exist for one decision; one call site is the only cure.
Common misconception: "We enforce on the server, so the UI predicate is just cosmetic and drift there doesn't matter." Drift toward the UI showing a forbidden action is annoying but safe, the server still blocks it. Drift the other way, the UI hiding an action that the server would actually allow, is invisible to users and testers alike, and it's exactly the direction that lets a stale, overly permissive enforcement rule survive undetected for months, because nobody's poking at it through the hidden UI. The two directions of drift are not equally dangerous, and "at least the server is safe" is not evidence the server stayed correct.

The workflow (copy this).

The goal isn't just "use one policy function" (that's Lesson 3). It's building the thing that proves you're still using it.

1. Identify every decision the app makes about "can X do Y to Z."
Grep for role checks, ownership checks, and any if that guards a mutation or a rendered control. Each one is a candidate policy decision. If you find the same shape of check in more than one file for the same action, you already have drift, this step alone often surfaces it before you write a single test.

2. Confirm there is exactly one policy entry point per decision.
Not one file, one function signature that both the capability endpoint (Lesson 7) and the query layer / route guard (Lesson 4) call, with the same arguments, and no local re derivation of the boolean anywhere else. If the UI check takes and the server check takes, they are not calling the same policy even if they live in the same file, they've each been handed a hand picked subset of state, which is its own form of drift risk.

3. Write a drift test: run both paths against the same fixture matrix and assert they agree.
This is the mechanical backstop. For a representative grid of (subject, resource, action) triples, call the capability path and the enforcement path and assert their answers are identical. This test should be agnostic to what the policy currently says, it doesn't assert "admins can edit," it asserts "whatever the enforcement path decided, the capability path decided the same thing." That framing is what makes it catch drift instead of just re testing the policy's content (Lesson 9 covers testing the policy's content; this test is narrower and structural).

If policy.can and policy.assertCan are two different functions, this test is really testing "did we implement both halves consistently by hand", which is better than nothing but still lets drift creep back in on the next change. The stronger version makes assertCan a thin wrapper. Then the drift test isn't proving two implementations agree, it's proving the wrapper still wraps, which is nearly impossible to break by accident.

4. Add a static check that forbids a second predicate from ever being written.
Tests catch drift once it's introduced and someone runs the suite. A lint rule or a code review checklist item ("no or checks outside policy.ts") catches it before it's merged. Grep based CI checks are cheap here: fail the build if an authorization shaped conditional appears outside the policy module.

5. Re run the drift test on every policy change, not just every code change.
Drift often isn't introduced by refactoring, it's introduced by a one line rule change that someone assumes is "obviously" symmetric (loosen the enforcement rule, forget the capability rule reads the same constant). Wire the drift test into CI so it runs on the same trigger as everything else; don't make it a manual step someone remembers to run.

Takeaway: the drift test's job is to fail loudly the moment the two paths could disagree, before that disagreement ships.

Produce the artifact.

Take a resource type from your own app (or the running example: posts owned by a user, editable by the author, an assigned team member, or an admin) and produce:
The single policy module, policy.ts (or equivalent) exporting and a thin assertCan wrapper built on top of it. No other file in the app contains a role check or ownership comparison for this resource.
The two consuming call sites, the capability endpoint from Lesson 7 calling, and the query layer guard from Lesson 4 calling (or filtering with directly at the row level).
The drift test file, the fixture matrix test from step 3 above, actually runnable, actually asserting agreement rather than asserting specific outcomes.
One deliberately broken commit, reverted, as a gut check, temporarily hand write a second predicate somewhere (simulate the mistake), run the drift test, confirm it fails, then revert. If your drift test passes with a stray second predicate in place, it isn't testing what you think it's testing, go back and tighten it before trusting it.

That fourth artifact is the actual proof. A drift test that has never been watched to fail is a test you're hoping works, not one you know works.

Pitfalls.
Testing agreement only at the "happy path" fixtures. If your matrix only covers "owner can edit their own post," you've tested that the policy is non empty, not that the two paths agree in the disagreement prone cases: cross org resources, soft deleted resources, resources mid transfer between owners. Drift hides in edges, not centers.
Making assertCan its own implementation "for performance." A common rationalization: "the enforcement path needs to short circuit for speed, so it can't just call can." Usually untrue, a boolean check is cheap, and even where it's true, wrap the fast path in a test that proves it's equivalent to the slow one, don't just diverge silently.
Treating the capability endpoint as advisory and skipping it in the drift test. If the UI derives its own boolean from raw user/resource fields instead of calling the capability endpoint's can, you've reintroduced a second predicate through the frontend, and no server side drift test will ever see it. The drift test has to include the actual code path the UI runs, not a server side stand in for it.
Drift tests that only run when someone remembers. A drift test not wired into CI is a drift test that exists in the repo's history as evidence you cared once, not as a running invariant. It must fail the build.
Conflating "drift test" with "policy correctness test." The drift test proves two paths agree with each other. It says nothing about whether the policy itself is right, an admin can do everything bug would pass a drift test cleanly, because both paths would agree that admins can do everything. Lesson 9's adversarial testing is what catches that; this lesson's test is narrower on purpose, and conflating the two gives false confidence.
Forgetting that "one policy" includes the data it reads. If can reads resource.orgId from a value the capability path fetched fresh but the enforcement path fetched from a stale cache, the two paths can call the identical function and still disagree, because they handed it different inputs. Drift can live one layer below the policy function, in what feeds it.

Terms used.
Policy drift, the state where the capability path and the enforcement path, which are supposed to derive from one rule, have diverged and now answer the same question differently.
Capability path, the code that answers "what may this user do," consumed by the UI (Lesson 7).
Enforcement path, the code that answers "is this specific request allowed," consumed by the route/query layer (Lesson 4).
Fixture matrix, a deliberately constructed grid of (subject, resource, action) combinations chosen to exercise edge cases (cross tenant, cross role, boundary ownership), used to drive both correctness and drift tests.
Thin wrapper, an enforcement function implemented as nothing but "call the capability function, throw if false," which structurally prevents the two from diverging rather than merely testing that they haven't.
Static check / lint rule, a build time (not test time) guard that rejects a class of code pattern (e.g., a role comparison outside the policy module) before it can be merged, catching drift by construction earlier than a runtime test can.

Going deeper.
Reread Lesson 3 ("One Policy, One Source of Truth"), this lesson is that one's proof obligation. If Lesson 3's design isn't in place, there's nothing here to test.
Reread Lesson 7 ("Capability Endpoints") for what the capability path's contract actually returns, the drift test's left hand side is exactly that contract.
Property based testing (if your stack has a library for it, e.g., fast check in JS, Hypothesis in Python) is a natural fit for the fixture matrix: instead of hand picking subject/resource/action combinations, generate random ones from your domain's real shapes and assert agreement on every generated case. This finds edge cases a hand written matrix misses.
The general software concept this lesson is an instance of is "single source of truth enforced by structure, verified by test", the same pattern shows up in schema validation (one schema drives both client and server validation) and in feature flags (one evaluation function drives both what's shown and what's allowed). If you've solved drift in one of those domains before, the instinct transfers directly.

Check yourself.
Two functions, canEditPost and assertCanEditPost, currently return consistent answers for every case your team has thought of. Why isn't that enough to call policy drift "solved"?

Because "consistent for every case we thought of" is a property of the current moment and the current authors' attention, not a structural guarantee. The two functions are independent expressions of the same rule; nothing in the code prevents someone from editing one without the other, and nothing catches it when they do except someone happening to test the exact case that diverged. Structural guarantees (one function, or a thin wrapper) plus a drift test that would fail on divergence are what make it solved, not current agreement.
Which direction of drift is more dangerous: the UI showing an action the server would actually reject, or the UI hiding an action the server would actually allow? Why?

The UI hiding an allowed action is more dangerous. The UI showing but server rejecting direction is self correcting, a user clicks it, gets an error, someone files a bug, it gets fixed. The UI hiding an allowed action direction is invisible: nobody clicks a button that isn't there, so nobody discovers the underlying enforcement rule has drifted permissive, and it can sit there as an unnoticed security hole (anyone who bypasses the UI, e.g. via direct API calls, gets access nobody intended).
A teammate says: "Our drift test passes, so our policy is definitely correct." What's wrong with that claim?

The drift test proves the capability path and the enforcement path agree with each other, it says nothing about whether what they agree on is actually right. A bug where the policy is too permissive (e.g., every authenticated user is treated as an admin) would pass a drift test cleanly, because both paths would consistently return "allowed." Proving agreement and proving correctness are different tests; correctness is Lesson 9's adversarial testing, not this lesson's drift test.
Why does making assertCan a thin wrapper around can (rather than a separately written function that happens to agree) matter for the strength of your drift guarantee?

A separately written function that "happens to agree" is only proven to agree at the moments someone tests it, the guarantee is only as strong as the test suite's coverage of the fixture space, and untested edges can silently diverge. A thin wrapper  makes divergence structurally impossible: there's only one implementation of the boolean logic, and the wrapper can't disagree with the thing it calls. The drift test on a thin wrapper is then testing that the wrapper still wraps (i.e., nobody sneaked custom logic into it), not re deriving agreement from scratch every time.
Your CI drift test has never once failed since it was written. Is that reassuring? What's the one thing you should do to trust it?

Not automatically reassuring, a test that has never failed might be a test that can't fail, i.e., it isn't actually exercising the disagreement case it claims to catch. The one thing to do is deliberately break the invariant (hand write a second, slightly different predicate somewhere) and confirm the test goes red, then revert. A drift test you've never watched fail is a test you're hoping works, not one you've verified works.

TL;DR.
Policy drift happens when the UI's "what may I show" and the server's "what will I allow" are two independently maintained predicates instead of two callers of one policy function, they start in sync and rot apart under normal, well intentioned edits.
Drift toward the UI over showing is safe and self correcting (server still blocks it, users report the error); drift toward the UI under showing is dangerous and invisible (an unnoticed, overly permissive server rule sits unexercised).
The structural fix is a single policy function  with enforcement implemented as a thin wrapper over it, not two hand synchronized implementations.
The proof is a drift test: run a fixture matrix of (subject, resource, action) through both the capability path and the enforcement path and assert they agree, this tests agreement, not correctness.
Correctness (is the policy's content actually right) is a separate concern, covered by adversarial testing in Lesson 9, don't conflate the two or you'll get false confidence from a passing drift test.
Validate the drift test itself by deliberately breaking the invariant once, confirming red, then reverting, an untested test is an assumption, not a guarantee.
Wire the drift test into CI so it runs on every change, especially rule only changes that "obviously" affect both paths symmetrically, that assumption is exactly where drift sneaks in.
Watch for drift one layer below the policy function too: identical policy code fed different (stale vs. fresh) input data will still disagree.


Part 13. Testing Authorization.

Testing Authorization.
If you can't prove it denies, you don't know that it denies.

Tier: 9/10 Testing Authorization Lesson handle:

Intuition.

Most test suites are written by people who are trying to make the feature work. That's exactly the wrong posture for authorization tests, because authorization only exists to stop things from working, for the wrong caller. A test suite optimized for "does the happy path succeed" will pass forever while a broken object level authorization hole sits three lines away, because nobody wrote the test that tries to fail on purpose.

Testing authorization is adversarial by nature. You are not the feature's advocate here, you are its attacker. You write the request that shouldn't work, and you assert that it doesn't. Every other kind of test in your suite asks "does this do what it's supposed to." Authorization tests ask "does this refuse what it's not supposed to", and that requires a completely different mindset, because a missing negative test doesn't fail loudly. It just quietly leaves a door unlocked, and nothing turns red until someone opens it in production.

This lesson is about building that adversarial posture into a repeatable structure: a matrix that forces you to enumerate every subject no resource no action combination instead of trusting your memory, cross tenant fixtures that catch the single most common real world authz bug, and a CI gate that makes "no test coverage for this endpoint" a build failure instead of a silent gap.

What's actually happening.

By the time you're testing authorization, you already have (from earlier rungs in this ladder) a single policy function that both your query layer and your capability endpoints call, one source of truth, checked deep in the data layer, composing role/org/resource scopes, and immune to IDOR by construction. Testing authorization is not about re deriving whether that policy is correct in the abstract; it's about proving, with executable assertions, that the policy actually produces the access decisions you believe it produces, for every combination of caller and target you care about, and that it keeps producing them after the next refactor.

There are three distinct things worth testing, and conflating them is why authz test suites end up both bloated and full of holes:

1. Policy unit tests. Call the policy function directly, in isolation, with synthetic subjects and resources. No HTTP, no database round trip (or a minimal in memory one). This is where the subject no resource no action matrix lives, it's cheap to run, cheap to extend, and it's the only place where testing every combination is actually tractable.

2. Query layer / repository tests. Prove that the scoped query actually filters rows, not just that the policy function returns the right boolean. This catches the gap between "the policy says no" and "the SQL still joined across the tenant boundary." This is where cross tenant fixtures earn their keep, two orgs, overlapping resource IDs, and an assertion that querying as org A never returns org B's rows.

3. Endpoint / integration tests. A smaller set of tests that hit the actual route with an authenticated but unauthorized request and assert the HTTP layer behavior: status code, no data leakage in the error body, and, critically, that the capability the UI would have shown matches the enforcement result. This is where you catch policy drift at the seam between enforcement and capability serving.

The temptation is to only write number 3, because it feels the most "real", you're hitting the actual API. But number 3 is the most expensive to write and the slowest to run, so it's also the one people under invest in once the deadline is close. The matrix belongs at layer number 1, where it's cheap. Layer number 3 should be a thin confirming slice, not where you first discover a subject no resource no action gap.

Three layers of authz tests feed one CI gate, the matrix does the heavy lifting because it's the cheapest to make exhaustive.

The subject no resource no action matrix.

The reason ad hoc authz tests miss cases is that nobody sat down and enumerated the space. A matrix forces enumeration. The axes:
Subject, every distinct role/relationship your policy branches on: owner, org admin, org member, org member of a different org, unauthenticated, a user who was removed from the org after the resource was created (stale membership), a service account, etc.
Resource, every distinct state the resource can be in that the policy cares about: draft vs. published, owned by self vs. owned by other, in org vs. cross org, soft deleted, archived.
Action, every distinct action the policy exposes: read, list, create, update, delete, and any resource specific verbs (approve, publish, export).

You don't need the full Cartesian product of every possible value, you need every policy branch covered at least once, plus the adjacent cases that are one field flip away from a correct branch (this is where bugs hide: the boundary, not the interior). A useful discipline: for every if in the policy function, there should be at least one test that exercises the true branch and one that exercises the false branch with as small a perturbation as possible from a passing case.

A policy branch isn't covered until both its grant case and its nearest neighbor deny case have tests.
Common misconception: "I tested that an admin can do X and a regular user can't, that's authz tested." Role only matrices miss the far more common bug class: a user with the right role but the wrong scope, an org admin of Org A trying to touch a resource in Org B, or an owner whose ownership was revoked but whose session token is stale. Role alone is one axis of three. If your matrix only varies role while holding org and resource state constant, you have not tested authorization, you've tested role gating, which is a strict subset.

Cross tenant fixtures.

IDOR and broken object level authorization (rung 5) are the single most common authz bug in real systems, and the reason they slip through is almost always the same: single tenant test fixtures. If your test database has one org, one set of users, and resource IDs that are never ambiguous, you can never write a test that catches "the query forgot to filter by org id", because there's nothing else for the query to accidentally return.

The fix is structural, not clever: every authz relevant test suite needs a fixture set with at least two tenants that overlap in every dimension except tenancy, same resource shape, similar looking IDs (ideally IDs that are adjacent or sequential if your system uses them, to catch enumeration), same role names, users with the same display name if your system allows that. The point is to make "same org" the only thing that distinguishes access, so any test that leaks across tenants is unambiguously a scoping bug, not a coincidence of the fixture data.

Two orgs with structurally identical, overlapping data is what makes a cross tenant test capable of catching a real scoping bug.

A minimal cross tenant fixture test looks like this in pseudocode:

That third case is the one people forget. It's tempting to assume "admin" implies broad access, but a well scoped policy composes role with org, an org admin's authority stops at their org's boundary (rung 6). If your cross tenant fixtures don't include an admin of the wrong org case, you haven't actually tested that composition; you've only tested that regular members are scoped, and quietly assumed admins are exempt from needing the same proof.

The default deny CI gate.

Deny by default (rung 2) is a design principle for the policy. A CI gate is what makes it an enforced principle for the test suite, because a design principle that nobody checks decays the first time someone is in a hurry.

There are two distinct gates worth having, and they catch different failure modes:
Coverage gate: every action has a negative test. For each route or query layer function guarded by the policy, CI fails if there is no test asserting a denied case. This is a linting style check, not a correctness check, it can be as simple as a script that walks your route table and cross references it against a manifest of "authz test exists for this action" that your test suite populates as it runs. It won't tell you the test is good, but it will stop someone from shipping a new mutating endpoint with only a happy path test.
Regression gate: the deny by default property itself. A single, cheap test (or small set of them) that doesn't test any specific feature but tests the shape of the policy function: call it with a subject/resource/action triple that matches nothing in the policy's rule table, and assert the result is deny, not throw and 500, not undefined behavior that happens to 403. If someone later refactors the policy into a big switch and forgets a, this is the test that catches it, and it should catch it in isolation, without needing to know about any specific feature's rules.

Two independent gates: one demands coverage exists, the other proves the fallback is still deny.

The coverage gate is the one teams skip because it feels like process overhead, but it's cheap to build once you already have the matrix, the matrix is the manifest. If your matrix is a data table (subject, resource state, action, expected result) that generates test cases programmatically, then "does every action appear at least once with expected result = deny" is a one line assertion over that same table, run as its own CI step separate from the feature tests themselves. That separation matters: you want the gate to fail on "nobody thought about the deny case for this new endpoint," not to be buried inside a feature test file where it's easy to silently skip.

The workflow (copy this).
Build the matrix as data, not as test functions. A table of rows, ideally in a format your test runner can iterate over (a fixture file, a describe.each/parameterized test construct, whatever your framework supports). Data first means adding a new case is adding a row, not writing new boilerplate.
Enumerate axes from the policy function itself, not from memory. Walk every conditional branch in the policy. For each branch, write down what subject property, resource property, and action it inspects. That list is your axis inventory, don't brainstorm axes separately from the code that will be tested.
For every branch, add a true case row and a nearest neighbor false case row. The false case should differ from the true case by exactly one field where possible (same user, resource moved to a different org; same resource, user's role downgraded). This is what catches boundary bugs instead of only interior bugs.
Build the two tenant fixture set once, reuse everywhere. Org A / Org B, overlapping resource shapes, overlapping looking IDs. Every query layer test and every endpoint test that touches authz pulls from this fixture set instead of ad hoc single tenant data.
Write the cross tenant IDOR tests explicitly, including the "right role, wrong org" case (admin of B touching A's resource), not just "user, wrong org."
Write the query layer tests separately from the policy function tests. Assert the policy function returns the correct boolean and, separately, that the actual scoped query never returns a cross tenant row even when asked. These can disagree even when both individually look correct, that disagreement is exactly what you're testing for.
Write the default deny regression test, an unmatched subject/resource/action triple must deny, tested in isolation from any specific feature.
Write a thin slice of endpoint tests that assert enforcement and capability agree. Same subject/resource combination, once through the actual guarded route (expect 403), once through the capability endpoint (expect the capability to say "not allowed"). This is the drift check from rung 8, made concrete as a test rather than an architectural claim.
Wire the coverage check into CI as its own step, failing the build if a policy guarded action has zero deny case rows in the matrix.
Re run the whole suite after any policy refactor before merging, and treat a matrix test going from fail then pass (i.e., you had to fix something) as a signal to ask whether the same class of bug exists elsewhere in the matrix.

Produce the artifact.

Write an (or inline PR description, if the surface is small) with these sections:
Axis inventory, subject values, resource state values, action values, each traced to the policy function line/branch it corresponds to.
The matrix itself, as an actual table or a link to the fixture file, not a description of one.
Cross tenant fixture description, what Org A / Org B look like, and explicitly list the "right role, wrong org" cases included.
The two CI gates, where the coverage check lives, what the default deny regression test asserts, and what "fails" looks like in CI output.
One paragraph naming what's deliberately out of scope, e.g., rate limiting, session fixation, or other adjacent security concerns this test plan does not cover, so nobody mistakes "authz tested" for "auth tested" or "secure."

If you can produce that document for a real endpoint in your own codebase, not a toy example, you've internalized this rung. If you find yourself unable to fill in the axis inventory because the policy function doesn't have clean branches to enumerate, that's a signal to go back to rung 3 before writing more tests: you can't build an exhaustive matrix against policy logic that isn't itself structured enough to enumerate.

Pitfalls.
Testing only the happy path and one 403. A single "unauthorized user gets 403" test gives false confidence, it proves the gate exists, not that it's positioned correctly for every subject/resource combination.
Single tenant fixtures. If your test data has one org, you structurally cannot write a test that catches cross tenant leakage, no matter how many assertions you add.
Testing the policy function but never the query. A policy function can return false correctly in a unit test while the actual repository method it's supposed to gate still executes an unscoped query, because nobody wired the check into the query layer at all. This is why layer number 2 (query layer tests) must exist independently of layer number 1.
Mocking the policy function in endpoint tests. If your endpoint tests stub out the policy check to always return true or false, you've disconnected the test from the actual enforcement code path, you're testing that your route calls something, not that the real policy produces the right answer. Endpoint level authz tests should exercise the real policy function, not a mock of it.
Coverage theater. A code coverage percentage on the policy file tells you lines executed, not decisions verified, 100% line coverage is trivially achievable by calling the function once with any input while still missing the entire cross tenant matrix.
Treating the default deny test as redundant with feature tests. It isn't. Feature tests exercise cases you thought of. The default deny regression test exercises the case you didn't, an input matching no rule at all, which is exactly the shape of bug a refactor introduces silently.
Letting the CI gate be advisory. A coverage check that logs a warning instead of failing the build gets ignored within a sprint. If the gate doesn't block merge, it isn't a gate.
Conflating "tested authz" with "tested auth." Verifying a token is valid, a session hasn't expired, or a password is correct is authentication testing. None of it proves the right resources are scoped to the right callers once someone is logged in. Keep the two test surfaces distinct, and say so explicitly in your test plan so reviewers don't assume authn tests imply authz coverage.

Terms used.
Subject no resource no action matrix, a systematic enumeration of every combination of caller identity/role, target resource state, and requested operation that a policy needs to decide on, used to drive parameterized authz tests.
Cross tenant fixture, test data deliberately constructed with two or more tenants (orgs) that overlap in every dimension except tenancy, so that any test failure across tenants is unambiguously a scoping bug.
Broken object level authorization (BOLA/IDOR), an authz bug where the server checks that the caller is authenticated but doesn't check that the caller is entitled to the specific object referenced by an ID in the request (rung 5).
Default deny regression test, a test that calls the policy with an input matching no explicit rule, asserting the fallback behavior is denial, independent of any feature specific test.
Coverage gate, a CI check verifying that every policy guarded action has at least one negative (deny) test associated with it, distinct from code coverage percentage.
Policy drift, divergence between what the enforcement path denies and what the capability serving path claims is allowed (rung 8); tested here via paired enforcement/capability assertions on the same input.
Nearest neighbor false case, a deny case test constructed by changing exactly one field from a known passing grant case, designed to catch boundary bugs rather than only interior ones.

Going deeper.
Re read rung 5 (IDOR & Broken Object Level Authorization) before writing cross tenant fixtures, the test plan here assumes you already understand why the bug happens at the query layer, not just how to assert against it.
Re read rung 8 (Killing Policy Drift) alongside the "endpoint tests" section above, the paired enforcement/capability test described here is the executable form of that rung's architectural claim.
OWASP's API Security project maintains ongoing public material specifically on broken object level authorization as a top real world API vulnerability class; worth a look for concrete historical examples if you want more worked cases than fit in this lesson (verify current specifics yourself, exact rankings and examples change across editions).
If your framework supports property based testing, consider generating subject/resource/action combinations rather than hand writing every matrix row, useful once the axis count grows past what's comfortable to enumerate by hand, though hand enumeration of policy branches (step 2 in the workflow) is still the right starting discipline even if generation takes over later.

Check yourself.
Why is a single "unauthorized user gets a 403" test insufficient evidence that authorization is correctly tested?
What specifically does a cross tenant fixture need to contain that a single tenant fixture cannot provide, and what class of bug does that unlock testing for?
Why should query layer tests exist separately from policy function unit tests, given that the policy function is the single source of truth?
What does a default deny regression test assert, and why is it not redundant with your feature specific negative tests?
What's the difference between a coverage gate and a code coverage percentage on the policy file, why is line coverage insufficient here?

Answers
It proves the gate exists somewhere, but says nothing about whether it's positioned correctly across every subject/resource combination, it doesn't catch the far more common bug of a wrong scope grant (right role, wrong org/owner) rather than a fully unauthenticated request.
It needs two (or more) tenants with structurally overlapping data, similar or identical local resource shapes, overlapping looking IDs, comparable roles, so that "same org" is the only thing distinguishing legitimate access. This unlocks testing for cross tenant leakage / IDOR, which single tenant fixtures cannot expose because there's no other tenant's data to accidentally leak.
Because the policy function returning the correct boolean in isolation doesn't prove the query layer actually calls it, or that the resulting scoped query is constructed correctly, a query can forget to apply a WHERE org id clause even while the policy function itself is perfectly correct. The two can diverge, so both need independent proof.
It asserts that an input matching no explicit rule in the policy results in denial, not an accidental allow or a crash. It's not redundant with feature tests because feature tests only exercise cases someone thought to write, the default deny test covers the case of anything unanticipated, which is exactly what a careless refactor (e.g., a switch statement missing its default branch) breaks silently.
A coverage gate checks that every policy guarded action has at least one test asserting a denied outcome, a decision coverage check. Code coverage percentage only measures which lines executed, which can hit 100% by calling the policy function once with any single input, without ever proving a cross tenant or wrong role case was denied.

TL;DR.
Authz testing is adversarial: you write the request that shouldn't work and prove it doesn't, this is a different posture from feature testing.
Test at three layers: policy function unit tests (cheap, exhaustive), query layer tests (catch scoping gaps), and a thin slice of endpoint tests (catch drift between enforcement and capabilities).
Build a subject no resource no action matrix as data, derived from the actual branches in your policy function, not from memory.
For every policy branch, test the true case and a nearest neighbor false case (one field flipped) to catch boundary bugs, not just interior ones.
Cross tenant fixtures need two tenants with overlapping data shapes and IDs, this is the only way to structurally test for IDOR/BOLA leakage.
Always include the "right role, wrong org" case, an admin of Org B touching Org A's resource, not just "wrong org regular user."
A default deny regression test (unmatched input becomes deny, tested in isolation) catches what feature tests can't: the case nobody thought of.
Wire a coverage gate into CI that fails the build if a policy guarded action has no negative test, advisory checks get ignored.
Don't mock the policy function in endpoint tests, and don't mistake code coverage percentage for decision coverage.
Keep authn tests and authz tests explicitly separate, proving login works proves nothing about whether the right resources are scoped to the right caller.


Part 14. The Authorization Seam.

The Authorization Seam.
Design the policy layer as a named architectural seam, one source of truth for filtering, enforcement, and capabilities, sized, audited, and explainable to the next engineer.

Tier: 10/10 The Authorization Seam Lesson handle:

Intuition.

You've spent nine lessons building pieces: a deny by default wall, a single policy function, query layer checks, scope composition, capability endpoints, drift tests. Each piece was correct in isolation. This lesson is about the moment those pieces stop being "things we did" and become "the thing that is our authorization system", a seam.

A seam, in the surgical sense, is where two tissues are joined so the join itself doesn't tear under stress. In software architecture, a seam is a boundary you can name, point at, and reason about independently of what's on either side of it. "The authorization seam" is the answer to the question: if a new engineer joined tomorrow and asked "where does this app decide who can do what," could you point to one place?

Most apps never get a real answer to that question. The answer is "it depends", some checks live in middleware, some in route handlers, some in SQL WHERE clauses written by whoever touched that file last, some in React components that hide buttons. Nine lessons ago that was the two place problem. This lesson closes the loop: it's not enough for the policy logic to be centralized in a file. The seam, the interface other code calls through, the tests that pin it, the review checklist that protects it, has to be a designed, sized, documented thing, or it will erode back into "it depends" within two quarters, one deadline pressured PR at a time.

What's actually happening.

Think of the authorization seam as having three properties that must all hold simultaneously, and each one is cheap to lose without noticing:

1. Single point of truth (structural). Every place that needs a yes/no or a filtered set, route guards, query builders, capability responses, background jobs, admin tools, calls the same policy functions. Not "calls functions that happen to agree today." Calls the same functions, so agreement is guaranteed by construction, not by convention. This is lessons 3 through 7 wired together: for decisions, scope builders for filtering, and the capability serializer that reuses both.

2. Enforced boundary (procedural). New code cannot bypass the seam without someone noticing. This is the part most teams skip. It's not enough that the policy layer exists, you need a mechanism that makes it costly to write a raw in a new route handler. That mechanism might be a lint rule that flags direct ORM calls in route files, a code review checklist item, a repository pattern that only exposes scoped query methods, or an integration test suite (lesson 9) that would catch the resulting IDOR. Different teams pick different enforcement mechanisms; the point is that some mechanism exists and someone owns it.

3. Auditable surface (observability). When something goes wrong, a support ticket says "I could see another org's data", there is one place to look, one policy function to read, one test suite to run to reproduce it, and ideally one log line that recorded the decision. If reconstructing "why did the server allow this" requires grepping five files and reading git blame, the seam has already failed even if the code happens to be correct today.

A useful mental model: the authorization seam is not a file, it's a contract. The contract says: "Every access decision in this system is computed by policy code that (a) is exercised the same way whether the caller is a filtered query, a route guard, or a capability endpoint, and (b) is tested adversarially with subject no resource no action coverage." A file can satisfy that contract today and fail it in six months if nobody's enforcing the boundary. Sizing, auditing, and explaining the seam, the three verbs in this lesson's brief, are how you keep the contract alive.

Every caller reaches decisions through the same two functions, and two mechanisms (tests, boundary guard) keep it that way over time.
Common misconception: "We have a policy.js file, so we have an authorization seam." Having centralized logic is necessary but not sufficient. A seam that nothing prevents you from bypassing is a suggestion, not a wall. The question that separates a real seam from a policy file that's slowly being routed around is: what happens when a new engineer, under deadline pressure, writes directly in a route handler? If the answer is "nothing, it merges," you have a policy file. If the answer is "the lint rule fails" or "the IDOR test catches it in CI," you have a seam.

The workflow (copy this).

This is the workflow for designing (or auditing an existing) authorization seam, not for writing one more permission check.
Inventory every access point. List every place in the app that reads or writes a resource whose visibility depends on who's asking: HTTP routes, GraphQL resolvers, background jobs, admin CLI tools, webhooks, scheduled reports, CSV exports. This list is usually longer than people expect, exports and admin tools are the most commonly forgotten.
Classify each access point by how it currently authorizes. Three buckets: (a) calls the shared policy layer correctly, (b) has its own bespoke check, (c) has no check (relies on the UI not offering the option, or on "nobody would type that URL"). Bucket (c) is your IDOR backlog from lesson 5.
Draw the seam boundary. Decide, concretely, what sits on the policy side (subject/action/resource becomes decision, and subject/resourceType becomes scope) versus what sits on the caller side (routes, resolvers, jobs). The boundary is the API surface: usually two or three functions total. If your policy layer has thirty entry points, it's not a seam, it's a library, collapse it.
Pick and install the boundary enforcement mechanism. Choose one that fits the codebase: a lint rule banning raw data access calls outside the repository/query layer, a repository pattern where the only exported methods are pre scoped, a required code review checklist item, or (minimum viable) a CI test suite from lesson 9 with enough coverage that any bypass fails a test. Write it down somewhere a new engineer will find it, this lesson's "explain it" step.
Migrate bucket (b) and close bucket (c). For each bespoke or missing check, replace it with a call through the seam. This is mechanical once the seam API is stable, it's lessons 4 7's work applied access point by access point.
Size the seam's test surface. Not "add some tests", build the subject no resource no action no tenant matrix from lesson 9 and make it a CI gate. The seam is only as trustworthy as the tests that would catch someone breaking it.
Write the one paragraph explanation. A README section or ADR (architecture decision record) that says, in plain language: here is where authorization lives, here is the API, here is how we know it's not being bypassed, here is what to do when adding a new resource type. This is the artifact below.

This is an audit and consolidate loop, not a one time build, repeat step 1 whenever a new resource type or access surface ships.

Produce the artifact.

Write a Seam Audit, a single markdown document (AUTHZ SEAM.md or an ADR) with four sections. Use your own app; if you don't have one handy, use a small multi tenant SaaS example (projects, orgs, roles) to fill it in concretely.

1. The access point inventory table.

2. The seam boundary definition. Name the exact functions (signatures, not implementations) that make up the seam's public API. Two or three functions is the target. If you can't name them in one sentence each, the boundary isn't drawn yet.

3. The enforcement mechanism, stated as a falsifiable claim. Not "we're careful." Something like: "Any route file that imports the ORM client directly (bypassing ) fails." Or: "The IDOR test suite in covers every route in the inventory table against every role no tenant combination; CI blocks merge on failure." Write the actual command someone could run right now to verify the claim.

4. The onboarding paragraph. Three to five sentences a new engineer reads once: where the seam lives, why it's shaped this way, and the one rule to follow when adding a new resource ("add your resource type to the policy's resource map and a row to the test matrix, don't write a new check by hand").

Producing this document is the exercise, writing it forces you to discover buckets (b) and (c) from step 2 that you didn't know existed. Teams that skip writing it almost always find, on the day of an incident, that the seam had quietly grown a fourth or fifth access pattern nobody remembered to route through policy.

Pitfalls.
Treating "we have a policy file" as done. The file is necessary; the enforcement mechanism that keeps new code routed through it is what actually protects you. Revisit the "what happens when someone bypasses it" question from the misconception box, if the answer is "nothing," the seam isn't real yet.
Forgetting non HTTP access points. Background jobs, admin CLIs, data exports, and webhooks are authorization surfaces too, and they're the ones without a UI reminding anyone to add a check. They're disproportionately where bucket (c) gaps live.
Letting the seam's API surface sprawl. If every new feature adds a new bespoke policy function instead of composing the existing role/org/resource scopes (lesson 6), the seam stops being one thing you can explain in a paragraph and becomes thirty things nobody remembers. Sprawl is the seam dying by a thousand additions, not one big bypass.
No owner. A seam without a named owner (a person or team who reviews PRs that touch it) drifts. This doesn't need to be a full time role, it can be "authz changes require review from X" in the CODEOWNERS file, but it needs to be someone's explicit job.
Confusing "audited once" with "audited." The seam audit artifact is a snapshot. It goes stale the moment a new resource type ships without a matching row in the test matrix. The artifact's value is in being re run, not in existing.
Building the seam but never testing the boundary itself. Lesson 9 taught you to test the policy decisions. This lesson adds testing the boundary, a test that literally checks "does anything reach the database without going through the scoped repository," not just "does the policy function return the right answer when called correctly." A perfect policy function that half your routes forget to call is not a seam.

Terms used.
Seam, an architectural boundary designed to be reasoned about, tested, and enforced independently of what's on either side of it; distinct from mere code organization.
Access point, anywhere in the system a caller reads or writes a resource whose visibility should depend on who's asking (routes, resolvers, jobs, admin tools, exports).
Boundary enforcement mechanism, the concrete thing (lint rule, repository pattern, CI gate, review checklist) that makes bypassing the seam costly or impossible rather than merely discouraged.
ADR (architecture decision record), a short, dated document explaining a structural decision and its rationale, meant to outlive the person who wrote it.
Seam audit, the inventory + boundary + enforcement claim + onboarding document produced by walking the workflow in this lesson.
Drift (carried from lesson 8), the state where enforcement and capability answers disagree because they were computed by separate code paths; the seam's entire purpose is making drift structurally impossible, not just tested against.

Going deeper.
Re read lesson 3 ( One Policy, One Source of Truth ) and lesson 8 ( Killing Policy Drift ) back to back, this lesson is the organizational and process wrapper around what those two made technically possible. The seam is what stops the "one policy function" from becoming "one policy function, plus four exceptions" a year later.
Look at how your team already enforces other cross cutting boundaries, logging, error handling, database transactions, and reuse the same enforcement mechanism (lint rule, code owners, architecture test) for authorization rather than inventing a new one. Consistency in how boundaries are enforced makes each individual boundary easier to remember.
If your codebase has an existing ADR (architecture decision record) practice, the seam audit from this lesson's artifact section is exactly ADR shaped, write it as one and get it into whatever review process your other ADRs go through, so the next architectural decision that touches authorization has to reckon with it explicitly.
Cross reference the sibling guide on authorization models, that guide covers what the policy logic computes (RBAC, ABAC, ReBAC and their tradeoffs); this seam is where that logic lives and how it stays trustworthy regardless of which model you chose. Same for web auth: authentication answers "who is this," the seam answers "what may they do," and the two must never be conflated in the same function.

Check yourself.
What's the difference between "a policy file exists" and "an authorization seam exists"?

A policy file is centralized logic. A seam additionally requires a boundary enforcement mechanism that makes bypassing that logic costly or detectable (lint rule, repository pattern, CI test gate), plus an owner and a written explanation. Without enforcement, new code can and eventually will route around the policy file under deadline pressure, and nothing will flag it.
Why are background jobs and admin CLIs disproportionately likely to be in the "no check" bucket?

They have no UI reminding a developer that a permission decision is needed, there's no button to hide or route guard pattern to copy. They're often written later, by someone focused on the job's logic rather than its authorization surface, and they don't show up in a route based audit if you only look at HTTP handlers.
What does it mean for a seam's API surface to "sprawl," and why is that a failure mode even if every individual check is correct?

Sprawl is when each new feature adds its own bespoke policy function instead of composing existing role/org/resource scopes, so the seam grows from two or three functions to dozens. Even if every function is individually correct, the seam stops being something one engineer can hold in their head or explain in a paragraph, which defeats the auditability property that makes it a seam rather than just more scattered logic.
Give a concrete, falsifiable way to state a boundary enforcement claim (as opposed to "we're careful about this").

State the actual mechanism and how to verify it right now, e.g.: "Any file under that imports the ORM client directly, bypassing, fails " or " covers every access point in the inventory against every role no tenant pair and blocks merge in CI on failure." The test of a good claim is that someone could run a command today and get a pass/fail answer.
Why is the seam audit described as something to re run, not something to file away after doing once?

The audit is a snapshot of access points and their state at one moment. Every new resource type, route, job, or export is a potential new access point that can land without a matching row in the test matrix or a call through the seam. Treating the audit as a one time artifact lets exactly the kind of silent drift back in that the seam was built to prevent.

TL;DR.
The authorization seam is a designed, enforced boundary, not just a centralized policy file, through which every access point (routes, jobs, admin tools, exports) reaches the same decision and scope functions.
Three properties must all hold: single point of truth (structural), enforced boundary (procedural, bypassing costs something), and auditable surface (one place to look when something goes wrong).
A policy file with nothing stopping new code from routing around it is a suggestion, not a seam.
Workflow: inventory every access point becomes classify (seam / bespoke / none) becomes draw the boundary (2 3 functions) becomes install an enforcement mechanism becomes migrate the gaps becomes build the adversarial test matrix as a CI gate becomes write the one paragraph explanation.
The artifact is a Seam Audit: access point inventory table, boundary API definition, a falsifiable enforcement claim with a runnable command, and a short onboarding paragraph.
Background jobs, admin CLIs, and exports are the most commonly missed access points because nothing in the UI reminds anyone to add a check.
Sprawl (bespoke checks accumulating instead of composing existing scopes) kills a seam's explainability even when every individual check is correct.
The seam needs a named owner and needs to be re audited as the system grows, it's a living contract, not a one time build.
This lesson closes the ladder: authentication (web auth) answers who, the models guide answers what shape the rule takes, and this seam is where that rule lives, is enforced, and stays trustworthy.


Part 15. Debug.

Permissions in Practice: Debugging at Staff Level.
Diagnosing the authorization seam when it's already broken, where a leak really lives, how to halve the search space, and when to stop root causing and stabilize.

Authorization bugs are cruel in a specific way: the happy path always passes. The logged in user sees their own data, the demo works, the code reads as complete, and every real bug lives in a path nobody exercised. So debugging this layer is not like debugging a feature, where you reproduce the failure and follow the stack. Here the failure is often silent success: a request that should have been refused and quietly wasn't. This playbook is about finding that silent success fast, cornering the classic nightmares, and knowing when to close the hole before you understand it.

Grounding in the route up: the seam, deny by default, fail closed vs. fail open, the one can, query layer scoping, IDOR/BOLA and BFLA, policy drift, the authorization matrix, and the 403 vs 404 decision.

How this layer fails.

The seam has a characteristic taxonomy. Learn to name the failure and you've half located it:
The missing check (silent open). An endpoint, usually one added later, never asks can at all. There's no wrong verdict to find because there's no verdict. This is the most common and most dangerous class, because it produces a successful response that looks identical to a legitimate one. Deny by default (rung 2) exists precisely to make this fail closed instead.
Object level leak (IDOR / BOLA). The check exists and passes, but it's the wrong check: an action type role check where an ownership check was needed. The role gate says "yes, you're an editor," and the unscoped fetch hands back a stranger's row. Consistently the number 1 real world authorization bug.
Function level gap (BFLA). The mirror image: the object check is fine but a privileged action (an admin route, a bulk operation) is exposed with no action level gate.
Policy drift. The enforcement path and the capability path disagree, the button promises what the endpoint refuses, or hides what the endpoint allows, because someone forked the policy logic "for convenience."
Fail open guard. The check runs but collapses under stress: it allows when the permission lookup returns nothing, throws, or times out. One flaky dependency and everyone is an admin.
Trusted client input breach. The server derives a scope from something the client sent about itself, a tenantId in the body, an ownerId in the payload, a role claim the client can set, turning a one line request into cross tenant access.
Mass assignment escalation. A write endpoint blindly binds request fields to the model, and the client slips in or. The authorization was fine; the input rewrote the subject.
Stale decision leak. A permission was correct when cached and wrong when used, a revoked grant still live in a cached capability map or a viewer blind cache.

The triage sequence, the first fifteen minutes.

Order matters because each step either localizes the fault or rules out a whole class, cheapest and most decisive first.
Confirm the direction of the failure. Is the server doing something it shouldn't (a leak, urgent, possibly a live breach), or refusing something it should allow (an over restriction, annoying, not bleeding)? This forks everything. A leak means you may skip straight to mitigation (see the last section) before you finish diagnosing. An over restriction you can debug calmly. Never confuse the two, treating a live leak as a "bug to investigate" costs you the window where you should have been closing it.
Attack it raw, as the wrong user. Reproduce outside the UI with a raw HTTP client and the wrong subject's token, because the UI lies about what's reachable. If with a peer's token succeeds, you now know it's a server side wall failure, not a frontend rendering quirk, and you've cut the entire client layer out of the search. This single move separates "the button is theater" from "the button is right but ugly."
Ask whether the check ran at all. Look at the decision log (or add a breakpoint in can) and check whether this request produced any verdict. No verdict means the missing check class, an un wired endpoint, and you're done localizing; the fix is wiring the guard. A verdict that came back allow means the check ran and was wrong, which is a different hunt.
If the check ran, inspect its inputs, not just its output. The verdict is usually right for the inputs it got, the bug is the inputs. Was the resource the loaded row or an ID off the URL? Was the org the session's org or one the client supplied? Was the subject the trusted token identity or a client asserted claim? Most "the policy is wrong" bugs are really "the policy was fed a lie."
Only then read the policy itself. By now you've ruled out missing checks, client layer noise, and bad inputs, so if you're still here the predicate in can genuinely has the logic wrong, a scope ANDed where it should be ORed, a missing state condition. This is the last place to look because it's the least often the actual fault, despite being where instinct sends you first.

Localizing the fault, cutting the search space.

The seam has three consumers, query, enforcement, capability, and the fastest bisections cut along their boundaries.
Bisect by layer with one raw request. A single raw call as the wrong user splits the entire problem: does the server leak (query/enforcement bug, keep going server side) or does only the UI show the wrong thing while the server correctly 403s (a capability/rendering bug, the wall is fine, the hint is wrong)? Two minutes eliminates half the stack.
Bisect the decision by scope. A real verdict is (rung 6). When a leak gets through, evaluate each term independently for the offending request: which one returned true that should have been false? Ownership passing for a non owner points at the query scope; org passing across tenants points at a client supplied tenant ID; role passing for an action it shouldn't points at the policy. You don't debug "the decision", you debug the one false term.
Bisect by call path for the missing check. If the leak is a missing guard, don't read every route. Run the route inventory: the endpoints without a policy binding are your suspect set, usually a handful. The bug is almost always the newest or the most copied handler.
Bisect drift by action identifier. When the button and endpoint disagree, line up the action string each side uses. Drift almost always lives where the identifiers diverged ( on the server, a hand rolled canApprove on the client) or where one side forked can. Same identifier + same function = no drift, mechanically.
Bisect stale decisions by cache boundary. If a revoked permission still works, the fault is between the grant store and the point of use. Bypass the cache and re test: if the leak vanishes, it's staleness, and the question becomes invalidation, not policy.

The hard bugs.

The classics that eat days. Each has a signature and a way a staff engineer corners it.
The IDOR that looks correct. The nightmare property is that it reads as finished, authenticate, check role, fetch by ID, return, and the demo works because the developer only ever views their own data. Corner it by ignoring the code's appearance and running the empirical test: seed two users in two orgs, request user B's object as user A by ID. If it returns anything but 404/403, the role check lied and ownership was never enforced. Then fix it structurally at the query (scope the fetch) rather than bolting on a post fetch if, because the if you add today is the one someone drops tomorrow.
Drift that only appears after a policy change. Everything's consistent, someone tightens enforcement to add a condition, and the capability path, hand forked for one screen months ago, doesn't move with it. Now the button says yes and the endpoint says no, but only for the newly conditioned case, so it passes every old test. Corner it with the consistency test over generated fixtures; if you don't have one, this bug is a recurring tax until you write it.
The fail open guard under load. Invisible until the permission store is slow or flaky, then it flips open, denies become allows precisely when the system is degraded and least observed. It's a heisenbug: it vanishes when you retest calmly because the dependency is healthy again. Corner it by fault injection, not by staring: make the permission lookup throw or time out in a test and assert the verdict is deny. If it isn't, you've found a guard that fails open, and the fix is to deny on absence/error/ambiguity everywhere.
The stale capability / viewer blind cache. A grant is revoked but a cached or an object cache keyed only by ID (not by viewer) keeps serving the old answer, so a de authorized user still acts, or worse, one user is served another's cached, permission bearing view. Prod only, because caches are cold in dev. Corner it by keying every permission sensitive cache on the viewer as well as the object, and by treating grant/revoke as cache invalidation events, not just DB writes.
Mass assignment privilege escalation. The endpoint binds request JSON straight to the model; a crafted or foreign orgId rewrites the subject or moves the object across a tenant boundary. The authorization logic is spotless, the input handling defeated it. Corner it by allow listing writable fields per role and asserting, in a test, that a request carrying a privileged field it shouldn't own is rejected or ignored, never silently persisted.

False trails.

Symptoms that reliably send people at the wrong cause. Recognizing them saves the day you'd have lost.
"It works in the UI, so it's secure." The single most expensive false trail in the domain. The UI hiding a button proves nothing about the endpoint; an attacker never touches your interface. Always confirm at the wall with a raw request before believing any UI based evidence.
"The IDs are unguessable UUIDs, so IDOR is impossible." Unguessability raises the guessing cost and enforces nothing, IDs leak through logs, referrers, shared links, and the client itself. A leaked but random ID is just as reachable as a sequential one. "Hard to guess" is never "authorized."
"The role check passes, so authorization is done." The role check answers action type, never this object. A passing role gate is exactly the disguise IDOR wears. A green role check should raise the ownership question, not close it.
"The 403 proves the resource is protected." A 403 on a resource the caller may not even know exists leaks its existence. The consistent behavior question (403 vs. 404) is itself a bug surface; a "correct" 403 can be an information disclosure, and inconsistent choice between 403 and 404 lets an attacker distinguish "exists but not yours" from "doesn't exist."
"The capability endpoint said deny, so we're covered." Capabilities are a rendering hint for a cooperating client, never enforcement. If your reason for skipping a server check is what the capability map returned, you've inverted the model and the mutation is wide open to a direct call.
"It only repro's sometimes, must be flaky, not a real bug." Intermittent authorization failures are often fail open guards under dependency stress or stale cache races, the two classes defined by intermittency. "Flaky" here frequently means "leaks exactly when you're not watching," which is the opposite of ignorable.

When to stop debugging.

Authorization has an asymmetry the rest of debugging doesn't: a live leak is exfiltrating real data while you investigate. So the stop condition is different, you don't root cause a bleeding wound first.

Mitigate first when it's a confirmed leak. If step 1 of triage established the server is doing something it shouldn't, serving cross tenant data, allowing an unauthorized mutation, stop root causing and stabilize. The rung 2 posture gives you the fastest safe lever: fail the endpoint closed. Disable the route, force the guard to deny all, or revoke the offending grant, deny by default means an over broad "no" is safe where an over broad "yes" is a breach. You can always relax a too strict wall calmly later; you cannot un leak data. The judgment call: the cost of the endpoint being down is almost always less than the cost of it being open, so when in doubt, close it.

Preserve evidence while you stabilize. Mitigating must not blind the post mortem. Before you flip the guard: snapshot the decision log for the offending requests, capture the exact raw request that reproduced the leak (subject, token, resource, response), and note which scope term was the one that wrongly passed. Prefer a narrow mitigation that keeps the system observable, force denying one action or one route, over a blunt one (yank a whole service) that destroys your ability to see whether the fix worked. The goal is: bleeding stopped, breach reproducible, forensic trail intact.

Root cause after the wall is closed. Once the endpoint fails closed and evidence is captured, you're back to the calm triage sequence, and now you can afford step 5, reading the policy itself, because nothing is leaking while you think. The staff signature is the sequencing: stabilize the breach, preserve the evidence, then find the truth. An over restriction bug you can debug live; a leak you close first and understand second.

See also.
Tools, the instruments this playbook reaches for (can, scoped repos, matrices, consistency tests, the decision log).
The route up (concepts), the ten rung ladder whose failures this playbook diagnoses.
IDOR & Broken Object Level Authorization, the deep rung behind the number 1 nightmare bug.
Killing Policy Drift, the consistency invariant behind the drift bugs.
Testing Authorization, turning these failures into permanent adversarial regressions.
Web Auth & Identity, the trusted subject layer beneath every check here.


Part 16. Tools.

Permissions in Practice: Tools.
The staff engineer's instrument panel for the authorization seam, the concrete things you build, run, and read to keep the button and the endpoint answering with one voice.

Authorization has almost no CLI. The "tools" of this domain are not commands you install; they are artifacts you build into the system, a policy function, a scoped repository, a capability endpoint, an authorization matrix, a route inventory, plus a handful of reading techniques for interrogating a live seam. A staff engineer's edge is knowing which instrument answers which question, and having wired most of them in before the incident, because the seam fails silently and you cannot grep your way to "who was allowed to do what, and why."

Everything below assumes the vocabulary of the route up: the seam (the same permission question answered in two places), deny by default, the one policy function, query layer scoping, capability endpoints, and policy drift.

The toolbox at a glance.

Core tools, deeply.

The can policy function, the mint.

What it is. One server side function, returning allow/deny, that is the single source of truth for every permission decision (rung 3). Enforcement calls it before mutating; the capability layer calls it to tell the client what to render; a background job calls it before acting on a user's behalf. Whether it's Pundit, CASL, Oso, a policy as code engine, or a hand rolled module doesn't matter, the shape is what matters: decisions computed in one place, everyone else reduced to "gather inputs, ask, obey."

How a staff engineer actually uses it. Not as a library choice, as a discipline of purity and inputs. The senior move is to keep can a pure function of trusted inputs only: the authenticated subject (from session/token, never a client asserted identity), the loaded resource (the real row, not an ID off the URL), and the action. The moment can reaches out to re fetch, reads request headers, or trusts a tenantId from the body, it stops being testable in isolation and starts being a place bugs hide. A staff engineer reviews policy changes as a diff of this one module and can read the entire authorization surface here instead of grepping a hundred call sites.

One power move. Make can return not just a boolean but a reason on deny ("org mismatch", "not owner", "resource locked"). That single change turns your audit log, your capability responses, and your debugging sessions from "no" into "no, because X", and reason codes are what make rung 10's explainability real instead of aspirational.

Blind spot. can tells you the verdict for inputs you actually pass it. It cannot tell you about the call site that never called it, the new endpoint that forgot to ask, the list query that filtered in the wrong place. A perfect policy function with one un wired route is still a breach. Coverage is the inventory's job, not can's.

The scoped repository / query scope, the wall built into the fetch.

What it is. A data access layer, repository, query builder, or ORM scope, that injects the caller's org and ownership constraints into the query itself (rung 4), so authorization becomes a WHERE clause the fetch cannot happen without. becomes "find order 123 that belongs to this caller's org and is owned or shared to this caller." A non matching row returns nothing, so no unauthorized object is ever loaded to leak.

How a staff engineer actually uses it. The real move is to make the scoped path the only path, to delete or quarantine the unscoped findById so a new engineer who has never heard of your tenancy model cannot write an unscoped read, because the safe query is the only one on the menu. Tutorial usage adds a scope to one query; staff usage makes unscoped access a compile time or lint time impossibility, so safety is the default and unsafety takes deliberate effort.

One power move. Thread the caller's scope through a request scoped context object that the repository reads automatically, so individual call sites can't forget to pass the org, the scope rides along invisibly and every query is filtered whether the author thought about it or not.

Blind spot. The scope only guards data that flows through it. Raw SQL, a reporting replica, an admin console on a different code path, a cache keyed only by object ID (not by viewer), or a background job running as a superuser all bypass it. The scoped repo makes the main path safe; it says nothing about the side doors.

The capability endpoint, shipping the answers, not the rules.

What it is. The server evaluates its own policy and hands the client the results (rung 7), so the frontend renders from verdicts instead of reimplementing policy in JavaScript. Two shapes: a coarse per user map ( becomes global action type abilities for gating nav and top level buttons) and per resource blocks attached to each object  computed by the same can the enforcement path uses.

How a staff engineer actually uses it. As a rendering hint with a hard security boundary underneath it, never as enforcement. The senior discipline is to compute capabilities from the identical policy function as enforcement, never a convenience fork "to make the response cleaner," because that fork is the drift you're trying to kill. And they design the per resource block to be batched from day one, because attaching permissions to a hundred row list the naive way is an N+1 permission explosion.

One power move. Reuse action identifiers verbatim between the capability block and the enforcement check ( means the same string in both), so the consistency test's mapping is mechanical and a mismatch is a typo you can lint for, not a semantic gap you have to reason about.

Blind spot. A capability endpoint describes what a cooperating client should draw. It has zero authority over an attacker who calls the mutation directly. If you ever start trusting the capability response as the reason you skipped a server check, you've inverted the whole model, capabilities are downstream of the wall, never the wall.

The authorization matrix, the map of the negative space.

What it is. A grid of subjects (owner, peer in the same org, admin, user in a different org, unauthenticated) crossed with resources and actions, where you deliberately mark and assert the cells that must be denied (rung 9). It's a design artifact first and a test generator second.

How a staff engineer actually uses it. As the thing they draw before writing the feature, to make the seam's negative space visible. The happy path cells fill themselves in; the value is forcing yourself to name what the cross tenant user, the same org peer, and the unauthenticated caller must not be able to do, because those are precisely the cells production forgets. A staff engineer keeps the matrix close to the code so it evolves with the feature instead of rotting in a wiki.

One power move. Turn the matrix directly into a parameterized test table, one row per (subject, resource, action, expected) tuple, so "the design" and "the test suite" are the same artifact and a new action with no denial cells is visibly, embarrassingly empty.

Blind spot. A matrix only covers the axes you thought to list. A subject class you didn't imagine (the service account, the impersonating support agent, the API token with a stale scope) has no row, so it has no assertion. The matrix disciplines known actors; it can't warn you about one you never modeled.

The consistency test, the drift alarm.

What it is. A test that, for a matrix of subjects and resources, asks the capability endpoint what it claims, then fires the real mutation, and asserts they agree: if capability says allow, the endpoint must allow the identical request; if it says deny, the endpoint must 403 (rung 8). When both are wired to the same predicate this passes by construction, the test exists to catch the moment someone re forks the logic.

How a staff engineer actually uses it. As the proof that replaces the hope. Rungs 3 and 7 make drift structurally hard; this test is what converts "hard" into "guaranteed until CI turns red." It also enforces the hint not enforcement contract from the other side: it proves the server would have denied even when the capability said deny, i.e. that hiding the button was backed by a real wall.

One power move. Run it over generated subject/resource fixtures rather than hand picked cases, so it explores cells a human wouldn't hand write, the drift usually lives in the combination nobody thought to enumerate.

Blind spot. It only checks the actions and resources it iterates. A capability you expose but forget to include in the test's action list drifts freely. Consistency testing narrows the gap; it doesn't prove the action set is complete, that's the inventory's job again.

The route / endpoint inventory, the deny by default enforcer.

What it is. A machine readable list of every route (or resolver, or handler) paired with whether it has a policy binding, wired as a CI gate that fails the build when an endpoint ships with no check, the executable form of deny by default (rungs 2 and 9). A companion harness hits every route unauthenticated and asserts none returns 200.

How a staff engineer actually uses it. To move "we should always add a check" from a code review hope to a gate that cannot be forgotten. The staff insight is that the most common authorization failure isn't a wrong check, it's a missing one on an endpoint added last quarter, and no amount of policy sophistication catches an endpoint that never asks. The inventory is the only tool that sees the un wired route.

One power move. Make the gate require an explicit opt out annotation for genuinely public endpoints (a visible marker), so "no policy" is always a build failure and "intentionally open" is always a reviewable, greppable decision, never an accident that looks identical to a bug.

Blind spot. The inventory proves a check exists, not that it's correct. A route bound to a policy that always returns allow passes the gate while leaking everything. Presence is necessary, not sufficient, the matrix and consistency tests cover correctness.

The decision log / audit trail, the black box recorder.

What it is. A record of consequential authorization decisions, who, what action, which resource, allow or deny, and why (the reason code from can), plus a log of grants and revokes (rung 10's auditability). Not verbose request logging; a deliberate, queryable trail of the verdicts that matter.

How a staff engineer actually uses it. As the instrument that answers "why did this request get allowed/denied?" during an incident, when reproducing the exact subject+resource state locally is impossible. A staff engineer designs the log so every denial is reconstructable ("denied because object.org ≠ caller.org"), which is only possible if can emits reasons, and treats access review as a query over this trail, not a spelunking expedition through app logs.

One power move. Log the reason code and the resolved scopes, not just the boolean. "Allowed" tells you nothing when you're hunting a leak; "allowed via share grant number 88 on org 12" tells you exactly which grant to revoke.

Blind spot. The log only captures decisions that went through can. The dangerous breach, the endpoint that never asked, leaves no denial and no allow, just a successful response indistinguishable from a legitimate one. Audit trails explain decisions made; they're blind to decisions skipped.

The raw HTTP client, the attacker's eye view.

What it is. curl, Postman, an editor REST client, any way to send requests without your frontend. The instrument that lets you do what every attacker does: ignore the UI and hit the endpoint directly.

How a staff engineer actually uses it. To test the wall, not the hint. The whole domain rests on "an attacker never uses your interface," so the staff habit is to confirm every guard by attacking it raw: send with a peer's token, increment an ID, replay a request with a different tenantId in the body, call the mutation the capability map said deny. If it doesn't 403 or 404, the button was theater.

One power move. Keep a small saved collection of "should be denied" raw requests (cross tenant read, ID increment, capability said no mutation) and re run it after every auth change, a two minute manual mirror of the consistency test for the paths you haven't automated yet.

Blind spot. Manual poking finds the bug you thought to try. It doesn't scale to the full matrix, it isn't a regression net, and a green manual check today says nothing about the endpoint someone adds tomorrow. It confirms; it doesn't guarantee. That's why the automated inventory and matrix exist.

Choosing under pressure.
"Is this endpoint actually protected, or just hidden?" becomes Raw HTTP client first. Send the request the UI won't let you send, with the wrong user's token. If it succeeds, nothing else matters until it 403s. Then find whether it's a missing check (inventory) or a wrong one (can + matrix).
"A user is seeing / can touch data that isn't theirs." becomes Query layer first. Almost every real object level leak is an unscoped fetch (IDOR/BOLA). Find the query, confirm it's scoped to org and ownership, and check whether a side door (raw SQL, cache keyed by ID, admin path) bypassed the scope.
"The button shows but the action 403s (or vice versa)." becomes That's policy drift. Consistency test first, does it even cover this action? Then check whether the capability path and enforcement path call the same can with the same action identifier, or whether someone forked the logic for convenience.
"We're adding a new feature with new permissions." becomes Authorization matrix first, before code. Draw the subject no action grid, name the cells that must be denied, and wire those into the test table so the feature can't ship with an empty negative space.

Setup that pays rent.

The staff move is that the incident is not the time to add logging, or the policy function, or the test harness. The seam fails silently, so the instruments have to exist before the failure. Wire these in early:
One can, emitting reasons, from day one. Retrofitting a hundred scattered checks into a single policy function after you have drift is a migration; starting with one oracle is a decision. Make it emit reason codes immediately, you cannot add explainability to an audit trail that only ever logged booleans.
A scoped repository as the only data path. Establish the scoped fetch before the codebase grows the unscoped habit. Every unscoped findById written this month is an IDOR you'll hunt next quarter.
The route inventory / deny by default gate in CI. Add it while you have three routes, not three hundred. Its entire value is catching the endpoint someone forgets, and someone forgets from the very first sprint.
A cross tenant fixture in the test harness. Two orgs, two users, seeded objects, so that attempting unauthorized access in a test is a one liner. If cross tenant access is hard to write as a test, nobody writes the negative assertions, and the negative space is exactly where the bugs live.
The decision log, queryable, before you need forensics. During an incident you cannot retroactively record why yesterday's request was allowed. Instrument the verdicts now so the black box has tape in it when the crash happens.
A saved "should be denied" request collection. Cheap insurance: a handful of raw cross tenant and ID increment requests you re run after every auth change, covering the paths your automation hasn't reached yet.

Wire these before the pressure, and a permission incident becomes a query against instruments you already have, instead of an archaeology dig through logs that never recorded the one thing you need.

See also.
Debugging at Staff Level, how to diagnose the seam when it's already broken.
The route up (concepts), the ten rung ladder these instruments serve.
Authorization models, RBAC / ABAC / ReBAC / policy as code, the models can implements.
Web Auth & Identity, how you know who the trusted subject is before you ask what they may do.


Part 17. Dictionary.

Permissions in Practice, Dictionary.

403 vs 404 (existence leak), The choice of whether an unauthorized request gets a 403 (forbidden, resource confirmed to exist) or a 404 (not found, existence not confirmed). Returning 403 for resources a user shouldn't even know about leaks their existence; returning 404 for genuinely missing resources when you meant 403 hides real bugs. The two failure modes cut in opposite directions, so the choice has to be deliberate per resource, not accidental.

action / verb, The thing being attempted on a resource (read, write, delete, approve, export). Authorization decisions are always a triple: can this subject perform this action on this resource? The verb is the middle term of that triple.

audit log, An append only record of who did what, to what, and when, especially authorization sensitive actions (grants, denials, ownership changes). Distinct from an application log; its job is to answer "who could see/change this and when" after the fact, often for compliance or incident response.

authorization matrix, A table mapping roles (or subjects) against resources/actions, showing which combinations are allowed. Useful as a design and test artifact: it makes the intended policy legible and gives you a checklist to turn into negative tests.

authorization seam, The single boundary in the system where "is this allowed?" gets decided, sitting between the request and the data. The core idea of this guide: there should be one seam, not one seam per layer, so that what the UI is allowed to show and what the server is allowed to return come from the same decision.

Backend for Frontend (BFF), A backend layer built specifically to serve one frontend's needs, often used as the place to compute and shape capability data (what a given screen should render) before handing it to the client. Useful for keeping capability shaping logic out of the client without turning every service into a general purpose API.

batch capability resolution, Computing "can I do X" for a whole list of resources in one pass (e.g., one query with joins) instead of one permission check per item. The fix for the N+1 permission check problem.

Broken Function Level Authorization (BFLA), An OWASP API Security category where a user can invoke an endpoint or function they shouldn't be able to (e.g., a regular user hitting an admin only action) because the server checked authentication but not whether this subject may perform this function. Distinct from BOLA, which is about which specific object, not which function.

Broken Object Level Authorization (BOLA), An OWASP API Security category, and the formal name for IDOR: the server authenticates the user but fails to verify they're allowed to access the specific object identified in the request. The most common API layer authorization failure.

can function, Shorthand name for a policy function with the signature, callable from anywhere in the code (route handler, query layer, template) so the same yes/no decision is reused instead of re implemented.

capability endpoint, An API endpoint whose job is to tell the client what the current subject is allowed to do (e.g., returning ), rather than the client guessing from role names or duplicating policy logic in the UI.

capability layer, The part of the system that exposes "what may I do" to the client, capability endpoints, per resource permissions, rendering hints, as opposed to the enforcement layer, which actually blocks disallowed actions. The capability layer can lag or be wrong without being a security bug, since it's UX only; the enforcement layer cannot.

confused deputy, A vulnerability pattern where a program with legitimate elevated privileges is tricked by a less privileged caller into misusing that privilege on the caller's behalf (e.g., a server side service account performing an action a direct user couldn't, because the request forwarded the caller's intent without re checking their authorization). The fix is to authorize using the original caller's identity, not the deputy's.

cross tenant fixture, A test fixture that seeds two (or more) tenants/orgs with overlapping resource shapes (e.g., both have a "document id 1") specifically so tests can assert that tenant A can never reach tenant B's data.

data access layer, The code layer responsible for actually reading/writing the data store (repositories, query builders, ORM calls). The natural place to enforce scoped queries, because every caller, routes, jobs, scripts, passes through it.

decision caching, Storing the result of an authorization check for a short time or a request's lifetime so it isn't recomputed on every call. Must be scoped carefully (per request or short TTL) since stale cached "yes" decisions after a permission change are a fail open risk.

default deny CI gate, An automated check (often a test or lint rule) that fails the build if a new route, resolver, or query doesn't have an explicit authorization check attached, operationalizing deny by default so it can't silently regress.

deny by default, A design stance where any request without an explicit "allowed" decision is rejected, rather than any request without an explicit "denied" decision being accepted. New routes, new fields, and new resource types are unreachable until someone deliberately grants access to them.

effective permissions, The final, resolved set of things a subject may do on a resource after all applicable rules (role, org, tenant, resource specific grants, denies) have been combined. What a can call or capability endpoint actually returns.

enforcement layer, Alias/complement to Policy Enforcement Point: the layer(s) in the codebase that actually stop or allow the action, as opposed to layers that merely inform the UI. Enforcement must happen at the query layer to be trustworthy.

explainability / decision reason, Attaching a machine readable (or human readable) reason to an authorization decision, e.g., "denied: not org member" vs "denied: role lacks permission", so denials are debuggable and auditable instead of an opaque boolean.

fail closed, When a policy check errors, times out, or hits an unhandled case, the system treats it as denied. The safe failure mode for authorization; pairs with deny by default.

fail open, When a policy check errors or is skipped, the system treats it as allowed. Almost always a bug in an authorization system, it turns any failure of the policy layer into a security hole.

field level authorization, Authorization scoped below the object level, to individual fields on a resource (e.g., any team member can view a customer record, but only finance can see the annual revenue field). Requires the policy layer to return per field, not just per object, decisions.

function level authorization, Whether a subject may invoke a given operation/endpoint at all, independent of which specific object it targets (e.g., "can this role call the delete user function"). See Broken Function Level Authorization for its classic failure mode.

grant / share, An explicit, resource specific record that gives a subject access to a particular object outside of what their role/org/tenant scope would otherwise provide (e.g., "share this document with this one user"). Grants are usually the most specific and highest priority layer in scope composition.

GraphQL resolver authorization, Enforcing authorization inside each field resolver (or a shared layer resolvers call into) rather than only at the top level query, since GraphQL lets a single request traverse into nested objects the top level check never examined.

IDOR (Insecure Direct Object Reference), A vulnerability where an application exposes a direct reference to an internal object (a database id, filename, key) in a URL or parameter, and lets a request substitute a different id without checking that the caller is allowed to access that object. The classic, colloquial name for what OWASP formally calls BOLA.

IDOR regression test, An automated test that takes an existing, working request and swaps in a resource id belonging to a different subject/tenant, asserting the response is a denial, written specifically to prevent an IDOR from being reintroduced.

least privilege, The principle that a subject should be granted only the access required for its task, no more. Drives design choices like narrow roles, scoped tokens, and writable field allow lists rather than broad "just in case" grants.

mass assignment, A vulnerability where an endpoint blindly applies all fields in a request body to a model, letting an attacker set fields they shouldn't control (e.g., or ) because the server never restricted which fields are writable. Prevented by a writable field allow list.

multi tenant isolation, The guarantee that one tenant's data is never visible or reachable from another tenant's requests, regardless of ids, joins, or bugs elsewhere in the app. Usually enforced via a tenant discriminator column plus scoped queries at the data access layer.

N+1 permission check, An anti pattern where a list of N resources triggers N separate authorization checks (often N separate queries), one per item, instead of one batched check, mirroring the classic N+1 query problem and causing the same performance pain.

negative test, A test asserting that a disallowed action is in fact denied (as opposed to positive tests, which assert allowed actions succeed). Authorization logic is disproportionately proven by its negative tests, since "it works when allowed" is the easy case.

object level authorization, Whether a subject may act on this specific instance of a resource (this document, this order), as distinct from function level authorization (may they call this operation at all). See Broken Object Level Authorization for the failure mode.

org scoped authorization, Authorization limited to members of a particular organization, broader than resource ownership, narrower than "any authenticated user." A common middle layer in scope composition.

OWASP API Security Top 10, A published, regularly updated list of the most critical API security risks, maintained by the Open Web Application Security Project. BOLA and BFLA are consistently at or near the top of that list, which is why they anchor this dictionary's authz failure terms.

ownership check, The specific, common case of an object level authorization rule that says "the subject may act on this resource only if they own/created it" (e.g., ). Simple to state, easy to forget to enforce.

per resource permissions, Permission data computed and exposed for a specific resource instance (e.g., "can I edit this document"), as opposed to global role information. What capability endpoints typically return.

policy decision point (PDP), The component that evaluates policy and produces an allow/deny decision, the can/policy function itself. Separated conceptually from the Policy Enforcement Point, which is where that decision is acted on.

policy drift, The gradual divergence between what different enforcement points believe the rules are, because the rules are duplicated in more than one place (e.g., route layer checks and UI checks evolve independently) and no longer agree. The core failure this guide's "single policy source of truth" design prevents.

policy enforcement point (PEP), The place in the request path where the PDP's decision is actually applied, the code that returns a 403, filters a query, or hides a field. For it to be trustworthy, it has to sit at the query layer, not just the route.

policy function, General term for a piece of code that encodes an authorization rule and can be called from multiple layers (route, query, UI capability computation) so the rule is defined once. See can function for the common concrete form.

policy source of truth, The single place in the codebase (or service) where authorization rules are defined, which every other layer, data filtering, route guards, capability endpoints, UI rendering, reads from rather than re implementing. The organizing idea of this guide.

privilege escalation, Gaining access to actions or data beyond what was granted, either by exploiting a bug (vertical: user becomes admin) or by moving sideways into another subject's/tenant's scope (horizontal: user reaches another user's data). BFLA and BOLA are the two most common routes to it in APIs.

query layer authorization, Enforcing authorization by shaping the database query itself (adding a clause) so that unauthorized rows are never fetched in the first place, rather than fetching everything and filtering/checking afterward. The guide's recommended enforcement point, because a bug here fails closed (empty result) rather than leaking data.

rendering hint, A piece of capability data used purely to decide what the UI shows or enables (e.g., hide the delete button), which is not itself a security control, the same action must still be blocked server side if attempted directly.

resource / object, The thing an action is performed on (a document, an order, a user record). The target term in the subject, action, resource authorization triple.

role scoped authorization, Authorization derived from a subject's assigned role (admin, editor, viewer) rather than from ownership or organizational membership specifically. One layer commonly composed with org and tenant scoping.

route layer authorization, Enforcing authorization only in the route/controller handler, checking "is this user allowed to hit this endpoint" without further restricting what data the query underneath returns. Necessary but insufficient on its own, it catches function level failures but not object level ones, which is why the guide insists enforcement also happen at the query layer.

scope composition, Combining multiple scoping layers (resource ownership, role, org, tenant) into one final authorization decision, typically by requiring all applicable scopes to pass (deny if any layer denies) rather than any one layer being sufficient alone.

scoped query, A database query that has authorization constraints (owner id, org id, tenant id) built into its WHERE clause, so it structurally cannot return rows the caller isn't allowed to see, rather than relying on a check to run after fetching. See query layer authorization.

scoped repository, A data access layer construct (e.g., a repository class) that is instantiated with a subject/tenant context and automatically applies scoped queries to every method it exposes, so callers can't accidentally bypass scoping by calling the "wrong" method.

session derived identity, The subject identity used for authorization decisions, taken from trusted server side session/token state rather than from any client supplied field (a request body's userId, a header). Using anything else opens the door to spoofing who the "subject" is.

subject / principal, The "who" in an authorization decision, the authenticated user, service account, or API client attempting an action. The first term in the subject, action, resource triple.

tenant discriminator column, A column present on tenant owned tables (e.g., tenant id) used to filter every query to a single tenant's rows. The mechanical backbone of multi tenant isolation; omitting it from a WHERE clause is one of the most common causes of cross tenant data leaks.

tenant scoped authorization, Authorization limited to a single tenant in a multi tenant system, the broadest common scoping layer, usually enforced first (before org or role scoping) via the tenant discriminator column.

trusted state, Any value used in an authorization decision that the server itself established and controls (session data, database derived role, server side computed org membership), as opposed to values a client could tamper with. Authorization decisions must be built only from trusted state.

two place problem, The failure mode where "what the UI shows the user they can do" and "what the server actually allows" are implemented as two separate pieces of logic that can disagree, the structural problem this guide's single policy source design exists to eliminate.

writable field allow list, An explicit list of which fields a given request/subject/role is permitted to set, used to build the update payload instead of trusting the request body wholesale. The standard defense against mass assignment.
