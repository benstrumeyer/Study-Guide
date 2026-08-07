# The Two-Place Problem
> Every app answers "what may this user do?" in two places — the UI and the server — and they must come from one rule.

**Tier:** 1/10 - The Two-Place Problem | **Lesson handle:** `the-two-place-problem`

## Intuition

Picture a bouncer standing outside a club, and a second bouncer standing at the bar inside, checking IDs again before pouring a drink. If the two bouncers use different rulebooks — one checks "21+", the other checks "looks over 18" — you get a club where some 19-year-olds drink at the bar but never should have gotten past the door, and some 22-year-olds get carded twice and turned away by a confused inside bouncer working from a stale list.

That's every web app with authorization logic. There's a bouncer at the door — the UI, deciding which buttons to show, which pages to render, which nav items to grey out. And there's a bouncer at the bar — the server, deciding which database rows to return, which mutations to allow, which files to serve. Two bouncers, two rulebooks, two places the same question gets asked: "is this person allowed to do this thing?"

The moment those two rulebooks are written separately — one in a React component, one in an Express route handler — they will drift. Not might. Will. Someone adds a new role to the UI dropdown and forgets the server-side check. Someone tightens a server rule for compliance and the UI still shows the now-forbidden button, so users click it and get a confusing 403. The two places disagree, and disagreement between the two places is not a cosmetic bug — it is the shape of nearly every real-world authorization vulnerability you will read about in a breach report.

This lesson is about naming that shape before you learn any of the fixes. You cannot fix a problem you haven't located. Once you can see "oh, there are two places, and they must agree," the rest of this guide is just increasingly rigorous ways to make agreement structurally guaranteed instead of hoped-for.

## What's actually happening

Every request that touches permissions passes through two distinct systems, running at different times, on different machines, with different stakes.

**Place one: the UI.** This runs on the user's device — a browser tab, a phone app — after your JavaScript bundle has already been downloaded and is sitting in their memory. Its job is *experience*, not *security*. It decides: show the "Delete Project" button or hide it. Enable the "Approve Invoice" action or grey it out. Redirect away from `/admin` before the admin page even renders. This is genuinely valuable work — a UI that shows fifty disabled buttons a user can never click is a bad UI. But everything the UI decides is a *suggestion* rendered in code the user fully controls. They can open dev tools, delete the `disabled` attribute, call your API directly with curl, or just read your bundled JS to find the endpoint you thought you'd hidden.

**Place two: the server.** This runs on infrastructure you control, after the request has already crossed the network and left the user's control. This is where the actual decision has to be enforced, because it's the last place before the resource (a database row, a file, a payment) is touched. If the server says yes, the action happens, full stop, regardless of what the UI showed.

Here's the trap: because both places are answering the *same question* — "can this user do this thing?" — it is extremely tempting to write the answer twice. Once as `if (user.role === 'admin')` in a React component. Once as `if (req.user.role === 'admin')` in an Express route. They look almost identical. They were probably written by the same person in the same sprint. And they will still diverge, because they live in different files, get touched by different PRs, and nothing forces them to change together.

Consider the sequence of a single click, and notice how many independent chances there are for the two rulebooks to say different things.

```mermaid
sequenceDiagram
    participant U as User
    participant UI as UI (browser)
    participant S as Server
    participant D as Database

    U->>UI: Clicks "Approve Invoice"
    UI->>UI: checkPermission(user, 'approve_invoice')
    Note over UI: Rule copy #1 lives here
    UI->>S: POST /invoices/42/approve
    S->>S: checkPermission(req.user, 'approve_invoice')
    Note over S: Rule copy #2 lives here
    alt server rule says yes
        S->>D: UPDATE invoices SET status='approved'
        D-->>S: OK
        S-->>UI: 200 OK
    else server rule says no
        S-->>UI: 403 Forbidden
        Note over UI: Button was shown, but server disagreed
    end
```

**Two separate rule copies must agree on every request, forever, or users hit dead-end clicks — or worse, unauthorized actions slip through.**

The diagram shows the *benign* failure mode: UI says yes, server says no, user gets a confusing 403. Annoying, but safe — the server is the real wall, so nothing bad happened, just a bad experience. The dangerous failure mode is the mirror image: UI says no (button hidden), but the request never actually gets checked server-side, or the server-side check is looser than the UI implied. In that world, the button being hidden was your *only* protection, and any user who bypasses the UI — which requires nothing more advanced than opening dev tools — walks right through.

This is why "the two-place problem" is really a *trust* problem. The UI cannot be trusted, because it runs on hardware you don't own. The server can be trusted, conditionally, because it runs on hardware you do own — but only if it actually checks, every time, on every path that reaches the resource. The two-place problem is what happens when a team quietly starts treating "the UI hid the button" as equivalent to "the server rejects the request." They are not equivalent. One is a hint. One is a wall. Confusing which is which is the seed of nearly every authorization bug in this guide.

> **Common misconception:** "We hid the delete button for non-admins, so non-admins can't delete things." Hiding a button changes what a user sees; it does not change what a user's browser can send. Anyone with dev tools open, or a REST client, or five minutes reading your JS bundle, can fire the exact HTTP request the button would have fired. If the server doesn't independently re-check permission on that request, the hidden button was never protecting anything — it was decoration.

There's a second, subtler version of the same misconception worth naming now because you'll meet it again later in this guide: "we checked permission at the top of the route handler, so we're safe." That's *closer* to correct — the server is at least in the loop — but it still leaves a gap if the actual data-fetching logic further down the call stack doesn't independently respect that same scope. A route-level check answers "can this user hit this endpoint at all?" It doesn't automatically answer "can this user see *this specific row* they asked for?" That distinction — checking at the route versus checking at the query — is exactly what Lesson 4 is for. For now, just notice that even within "the server," there can be more than one place the check needs to happen, which is a preview of why this guide eventually converges on a *single* policy function rather than scattered checks.

## The workflow (copy this)

You don't need code yet to internalize this — you need a habit of *locating* every permission decision in a system before you judge whether it's handled correctly. Use this checklist whenever you're reading, reviewing, or designing a feature that touches "who can do what."

1. **List every place a permission question gets asked.** Grep your codebase (or read the design doc) for anything shaped like "if the user is X, allow/hide Y" — role checks, ownership checks, plan-tier checks, feature flags gated by role. Write each one down with its file and line, or its screen and control.
2. **Sort each item into UI or server.** Be honest about ambiguous cases — a Next.js server component that checks a session might *feel* like UI but actually run server-side; a client-side "middleware" redirect might feel like enforcement but is just a suggestion the user can skip by hitting the API directly.
3. **For every UI-side check, ask: "is there a server-side check that enforces the same rule, independent of what the UI decided?"** If the answer is no, or "I think so, somewhere," that's a gap. Flag it.
4. **For every server-side check, ask: "where does the rule itself live — is it a fresh `if` statement, or a call into one shared definition?"** A fresh `if` statement is a second rulebook waiting to drift from the first, even if today it happens to match.
5. **Trace one specific action end to end**, the way the sequence diagram above does, from click to database write. Name every hop where a decision is made. This is the single highest-value exercise in this lesson — do it for your riskiest feature (money movement, PII access, destructive deletes) before you do it for anything low-stakes.
6. **Write down the mismatch you find, in plain language**, not as a ticket yet — just "UI hides X for role Y, but the server endpoint behind X doesn't check role at all" or "UI and server both check role, but they read it from different fields (`user.role` vs `user.permissions[]`)."

That last step is the artifact this lesson asks you to produce.

## Produce the artifact

Pick one real feature from a codebase you know (your current job, a side project, or a well-known open-source app whose source you can read) that has a visible permission-gated action — an admin panel, a "delete my account" button, an "invite teammate" flow, anything with a role or ownership check attached.

Write a short **two-place map**, three to six lines, in this shape:

```
Feature: <name>
UI check:     <file/component> — <what it checks, in plain English>
Server check: <file/route>     — <what it checks, in plain English>
Same rule?    <yes / no / unsure — and why>
Risk if UI check is bypassed: <what a user could do by skipping the UI entirely>
```

If you genuinely cannot find a server-side check for a UI-gated action, that is not a failure of the exercise — that's the exercise working. You've just found a real gap, and naming it precisely (which file, which endpoint, what's missing) is the deliverable. Keep this map; later lessons in this ladder will ask you to fix exactly this kind of gap, so a real example beats a hypothetical one every time.

## Pitfalls

- **Treating "the UI hid it" as equivalent to "the server blocks it."** This is the whole lesson in one sentence, and it's worth repeating because it's the single most common authorization mistake in production code. Hidden is not denied.
- **Assuming a framework's routing guard is the same as a query-layer check.** A router that redirects unauthenticated users away from `/admin` is doing UI-adjacent work (often it even runs server-side, e.g. Next.js middleware), but it typically checks *identity*, not fine-grained *permission on a specific resource*. "Logged in" and "allowed to see invoice #42" are different questions.
- **Writing the rule twice "for now" and meaning to unify it later.** Later rarely comes. The moment a rule is written in two places, it has already started drifting — the only question is how long until someone notices.
- **Only testing the happy path through the UI.** If your test suite only ever drives the app through rendered buttons, it will never notice that the server-side check is missing, because the UI never lets you attempt the forbidden action. Testing authorization means attempting the action *around* the UI — direct API calls, changed IDs, forged roles. (Full treatment in Lesson 9.)
- **Confusing "checked somewhere on the server" with "checked at the right layer."** As flagged above, a route-level guard and a query-level scope answer different questions. Don't let a passing route-level check give you false confidence about row-level access — that's Lesson 4 and Lesson 5's territory, but the seam starts here, in not knowing there are two places at all.
- **Forgetting that "the server" can itself become two places.** If you have a REST API and a GraphQL API, or a web backend and a separate mobile backend, each surface that independently re-implements the rule is a fresh chance for drift. The two-place problem isn't strictly "UI vs server" — it's "any two independent implementations of the same permission rule."

## Terms used

- **Authorization (authz):** The question "what is this authenticated user allowed to do?" — distinct from authentication ("who is this user?"). This guide is entirely about authorization; see the companion web-auth guide for authentication.
- **Enforcement:** The server-side act of actually blocking or allowing an action based on a permission decision. Enforcement is what makes a rule real; a UI hint without enforcement is not a rule, it's a suggestion.
- **Client / UI layer:** Any code running on infrastructure the user controls — browser JS, a mobile app binary, a desktop app. Can be inspected, modified, or bypassed by a sufficiently motivated user, so it cannot be the final word on any permission decision.
- **Server / trusted layer:** Code running on infrastructure you control, which the user cannot directly inspect or modify. This is the only layer capable of true enforcement.
- **Drift:** The state where two independent implementations of "the same" rule have quietly diverged — often invisibly, because each one still works fine on its own, and only a side-by-side comparison (or an exploit) reveals the mismatch.
- **Route-level check:** A permission check performed at the top of a request handler, before any business logic runs — answers "can this user hit this endpoint at all," not "can this user see this specific record."

## Going deeper

- This lesson deliberately stays at "notice the two places exist." The next rung, **Deny by Default**, narrows in on *how* the server-side wall should be built so that a missing check fails safe instead of failing open.
- If you want the authentication half of the picture — how the server knows *who* is making the request in the first place, before it can even ask what they're allowed to do — that's covered in the companion **web-auth** guide; this guide assumes identity is already established and picks up at "now what can they do."
- The models-focused **authorization** guide (the one this guide sits "above") covers the *shapes* of permission models themselves — RBAC, ABAC, ACLs, ReBAC — as data structures. This guide assumes you'll pick one of those models and instead focuses on the *seam*: how one server-side policy, whatever model it's built on, ends up driving both data filtering and UI capabilities without drifting. Worth reading in either order, but they answer different questions.

## Check yourself

<details>
<summary>Q1: A button is disabled in the UI for non-admin users. Is that sufficient protection for the action behind it? Why or why not?</summary>

No. Disabling a button only changes what the browser renders; it does nothing to the HTTP request the button would have sent. Any user can bypass the UI entirely — dev tools, curl, a REST client — and hit the underlying endpoint directly. The only real protection is a server-side check that runs independent of whatever the UI decided to show.
</details>

<details>
<summary>Q2: Your team has a route-level check (`if (req.user.role !== 'admin') return 403`) at the top of every admin endpoint. Does that fully solve the two-place problem?</summary>

It solves the *UI-vs-server* half — actions are now enforced on the trusted server, not just hinted at in the client. But it doesn't automatically solve fine-grained access: a route check answers "is this user an admin at all," not "does this specific record belong to a scope this admin can touch." If the underlying query doesn't also scope by tenant/owner/resource, you can still have a gap — just one layer deeper. That's the subject of Lesson 4 (query-layer checks) and Lesson 5 (IDOR).
</details>

<details>
<summary>Q3: Why is "we'll unify the two rule copies later" a risky plan?</summary>

Because the moment a permission rule is written in two independent places, nothing forces them to change together. Every future edit to either copy is a fresh chance for the two to diverge, silently, with no error until someone notices a mismatch — often via a bug report or a security incident rather than a code review. "Later" requires someone to remember and prioritize an invisible problem, which is exactly the kind of task that keeps losing to visible, urgent work.
</details>

<details>
<summary>Q4: Is the two-place problem strictly about "frontend vs backend"? Give an example where it isn't.</summary>

No — it's about any two independent implementations of "the same" permission rule. Example: a company with both a REST API and a GraphQL API in front of the same database, where each API layer has its own hand-written permission check for "can this user edit this record." Both are technically "the server," both are trusted infrastructure, and they can still drift from each other exactly like a UI check and a server check can.
</details>

<details>
<summary>Q5: What's the difference between a UI-side permission check and a server-side one, in terms of what each is actually capable of guaranteeing?</summary>

A UI-side check can only guarantee what gets *rendered* — it shapes experience, not security, because the code runs on infrastructure the user controls and can inspect or modify. A server-side check, if actually present and exercised on every code path that touches the resource, can guarantee what *happens* — because it runs on infrastructure the requester cannot alter. Only the server-side guarantee is a real wall; the UI-side one is a hint that a well-behaved client chooses to respect.
</details>

## TL;DR

- Every permission decision gets asked twice: once by the UI (which controls what's *shown*) and once by the server (which controls what's *enforced*).
- The UI runs on the user's device and can always be bypassed — it is a hint, not a wall.
- The server is the only place that can actually enforce a rule, because it's the only layer the user doesn't control.
- Writing the same rule twice — once in UI code, once in server code — guarantees eventual drift; nothing forces the two copies to stay in sync.
- The dangerous failure mode is UI-says-no with no matching server check; the annoying-but-safe failure mode is UI-says-yes with server-says-no.
- Even "the server" can silently become two places (REST vs GraphQL, web backend vs mobile backend) — the real principle is "any two independent implementations of the same rule will drift."
- A route-level server check ("is this user an admin") is not the same guarantee as a query-level check ("can this user see this specific row") — more on that starting in Lesson 4.
- Habit to build now: for any permission-gated feature, trace the click end to end and name every hop where a decision gets made — that's the two-place map this lesson asks you to produce.
- This lesson only *names* the problem. The rest of the ladder is about making one rule the only rule, so agreement becomes structural instead of hoped-for.
