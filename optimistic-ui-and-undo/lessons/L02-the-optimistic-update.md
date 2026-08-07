# The Optimistic Update
> Show the expected result the instant the user acts, and let the network catch up in the background.

**Tier:** 2/10 - The Optimistic Update | **Lesson handle:** `the-optimistic-update`

## Intuition

You star a message in a chat app. The star fills in immediately — no spinner, no "saving..." label, nothing. You keep typing your next message. Somewhere in the background, a request went out to persist that star, and by the time you'd notice a spinner even existed, it already succeeded.

That's the trick. Not a technical trick — a betting trick. The app looked at the action you just took, decided "this is going to work," and drew the future before the present confirmed it. It's optimism in the literal sense: an assumption that things will go well, made explicit in code.

Contrast this with the honest-but-slow version: you tap star, a spinner appears, you wait 200ms, then the star fills in. Both versions end in the same place. Only one of them made you wait for information you didn't actually need yet. The previous lesson established that the round-trip wait is a choice, not a law. This lesson is the first concrete technique for refusing that wait: update local state to the guessed outcome now, and reconcile with the server's answer later.

The word "optimistic" is doing real work in the name. It's not "instant update" or "local-first update" — it's *optimistic*, because it's a bet. You're staking the UI's honesty on the request's near-certain success. Most of the time you win that bet. This lesson is about knowing when the bet is a good one, and exactly what it means to place it.

## What's actually happening

Strip away the UX framing and look at the mechanics. A normal ("pessimistic") mutation looks like this:

1. User performs an action.
2. UI enters a loading/pending state (spinner, disabled button, skeleton).
3. Request goes to the server.
4. Server responds.
5. UI updates to reflect the response.

The user experiences steps 2 through 4 as dead time. Nothing they can look at has changed since they clicked. An optimistic update collapses this by moving step 5 earlier:

1. User performs an action.
2. UI updates *immediately* to the expected result, using state computed on the client.
3. Request goes to the server in the background.
4. Server responds.
5. UI reconciles: either it silently confirms the guess was correct (usually a no-op), or — much more rarely — it corrects course.

The load-bearing shift is between steps 2 and 5. In the pessimistic version, the UI's displayed state and the server's authoritative state are updated together, so they're never out of sync — a comforting invariant. In the optimistic version, you deliberately break that invariant: for the duration of the request, the UI is *ahead* of the server. It's showing something that is true on your screen but not yet true anywhere durable.

This is not cheating or lying to the user — provided the odds are actually good and provided you're willing to correct visibly when they aren't (that correction is next lesson's territory: Rollback on Failure). What you're doing is making a probabilistic judgment about the mutation and rendering its most likely outcome instead of its current uncertain status. Most UI frameworks default to rendering *known* state. Optimistic UI renders *predicted* state, on purpose, because for a huge class of mutations the prediction is correct essentially every time.

### Why the bet is usually good

The reason optimistic UI works at all — the reason it isn't reckless — is that most mutations in most apps have failure rates low enough that showing the guess is +EV (positive expected value) almost every time a user acts. Three properties make a mutation a good optimistic-UI candidate:

- **The client can compute the expected result.** Toggling a boolean, incrementing a counter, appending an item to a list, removing an item — these are all mutations where the client already knows what "success" looks like before asking the server, because the transformation is simple and the client holds the "before" state.
- **The operation is likely to succeed.** Liking a post, archiving an email, renaming a note — barring a network outage or an expired session, these almost always succeed. Contrast with "submit payment," which fails often enough (declined cards, fraud holds, insufficient funds) that showing "Payment successful" optimistically would be a bad bet even before you consider the blast radius of being wrong.
- **Being wrong is cheap to undo.** If the guess is wrong, can you correct it without real damage? A wrong guess about a like-count is invisible after rollback. A wrong guess about "message sent" that later reveals itself as "message failed, actually still in your drafts" is a bigger deal but still recoverable. A wrong guess about "funds transferred" is not something you want to be casually wrong about even for a few seconds.

Notice these three properties compound. A mutation with high predictability, high success probability, and low cost-of-being-wrong is a slam dunk for optimistic treatment. A mutation missing any one of them deserves more caution — not necessarily "never optimistic," but "optimistic with real care in the reconciliation and correction path," which later lessons cover in depth.

> **Common misconception:** "Optimistic UI means we assume everything works and only handle errors as an afterthought." No — optimistic UI means you render the predicted state confidently while *still* tracking the request's real lifecycle underneath. The optimism is about what the user sees, not about how carefully you engineer the correctness path. A well-built optimistic mutation has just as much error handling as a pessimistic one — arguably more, because now you also have to un-paint a picture you already showed.

### The three pieces of every optimistic update

Every optimistic update, no matter the framework, is built from the same three pieces:

1. **The prediction function.** Given current state and the action, compute the new state as if the server had already agreed. For a "toggle like," this is trivial: flip the boolean, adjust the count by ±1. For "add a comment," it's building a comment object with a temporary ID, the known author, the typed text, and a timestamp of "now."
2. **The apply.** Write the predicted state into whatever the UI reads from — local component state, a client-side cache (React Query, SWR, Apollo cache, a Redux store), or a local database. The UI re-renders off this write exactly like it would for any other state change, because it doesn't know or care that this state is a guess.
3. **The background request.** Fire the actual mutation to the server. Its response is what step 5 in the lifecycle (settle and reconcile — next lesson) will use. For this lesson, treat the request as "sent" and assume it succeeds; the mechanics of what happens when it comes back are the mutation lifecycle's job.

The important discipline here: pieces 1 and 2 must happen *before* piece 3's response arrives — ideally synchronously, in the same event handler that responds to the user's click or keystroke. If you `await` the request before touching UI state, you've reintroduced the wait you were trying to eliminate. The prediction has to run on data the client already has, with no server round-trip in the critical path.

```mermaid
sequenceDiagram
    participant U as User
    participant UI as UI State
    participant S as Server

    U->>UI: Click "Like"
    UI->>UI: Apply predicted state (liked=true, count+1)
    Note over UI: Screen updates now — 0ms wait
    UI->>S: POST /like (async, in background)
    S-->>UI: 200 OK (arrives later)
    Note over UI: Confirms guess was correct (next lesson)
```
**The UI updates in the same tick as the click; the network call rides along in the background, unseen.**

## The workflow (copy this)

A concrete, repeatable shape for adding an optimistic update to an existing mutation:

1. **Identify the current state shape.** What piece of state does this action change? (a boolean flag, an array, a count, an object field.)
2. **Write the prediction function first, in isolation.** Given `(currentState, action)`, return `newState` — pure, synchronous, no network. Test it can be called with no side effects.
   - If you can't write this function without knowing something only the server has (a generated ID, a computed price, a validated value) — stop. That's a signal this mutation may not be a clean optimistic-UI candidate, or that you need placeholder values (a temp ID) for the parts you can't predict.
3. **Apply the prediction to local state synchronously**, in the same handler that fires on user action — before starting the network request, not after.
4. **Fire the network request without awaiting it before the UI update.** The request runs concurrently with the user seeing the new state.
5. **Mark the affected state as pending, if the UI needs to visually distinguish "guessed" from "confirmed."** (This is often skipped for very safe mutations like a like-count. It matters more for anything the user might look at twice, like a still-uploading attachment.) This pending flag is what the *next* lesson's settle/reconcile step will clear.
6. **Decide — deliberately, not by default — whether this mutation belongs on the optimistic path at all.** Run it through the three properties above: predictable, likely-to-succeed, cheap-to-undo. Write that reasoning down somewhere near the code (a comment or a short design note), because six months from now someone will add a new destructive branch to this mutation and needs to know why it was safe to be optimistic in the first place.

Step 2 deserves emphasis: the discipline of writing the prediction function as a pure, isolated unit — separate from the network call — is what keeps optimistic UI code from turning into a tangle of `try/catch` blocks with UI-mutation side effects scattered everywhere. It also makes the function trivially testable without mocking a network layer.

## Produce the artifact

Build a small, framework-agnostic optimistic "like" toggle. This is deliberately minimal — no library, no server — because the goal is to see the shape of the technique with nothing hidden behind an abstraction.

```javascript
// --- Piece 1: the prediction function (pure, synchronous, testable alone) ---
function predictLikeToggle(post) {
  return {
    ...post,
    liked: !post.liked,
    likeCount: post.liked ? post.likeCount - 1 : post.likeCount + 1,
  };
}

// --- Pieces 2 & 3: apply immediately, fire request in background ---
function handleLikeClick(post, setPost, api) {
  const predicted = predictLikeToggle(post);

  // Piece 2: apply now — UI re-renders with the guess, zero wait
  setPost(predicted);

  // Piece 3: fire the request without awaiting before the UI update above
  api.toggleLike(post.id, predicted.liked)
    .then((serverPost) => {
      // Settle & reconcile: covered in depth next lesson.
      // For now: trust the guess was right, adopt server truth if it differs.
      setPost(serverPost);
    })
    .catch((err) => {
      // Rollback on failure: covered in depth in the next-but-one lesson.
      // For now: just don't leave a wrong guess standing forever.
      setPost(post); // revert to pre-click state
      console.error('Like failed', err);
    });
}
```

Notice what's *not* here yet: no snapshot variable saved for a careful rollback, no pending/error UI states, no idempotency key on the request, no handling for "the server's count already changed because someone else also liked it." Those are exactly the next several lessons. This artifact intentionally shows only the optimistic-update mechanism in isolation — predict, apply, fire — so you can see it clean before the surrounding machinery gets added.

Try it yourself: take a mutation from your own codebase — ideally something safe like a toggle, a tag add, or a draft save — and split its handler into the three pieces above. If you can't cleanly write the prediction function without an `await`, you've found the boundary of where naive optimism runs out.

## Pitfalls

- **Awaiting the request before updating the UI.** This is the single most common way people think they've built an "optimistic" update but actually haven't — they still `await api.call()` and only *then* set state, just skipping the spinner. That's not optimistic, that's just missing loading feedback. The state update must happen before the response is known.
- **Predicting state you can't actually predict.** Trying to optimistically show a server-generated price, a computed tax total, or an ID assigned by the database invites showing wrong information confidently. If part of the result is unknowable client-side, either compute a placeholder explicitly (and mark it as such) or don't optimistically render that part.
- **Applying the optimistic update to shared/global counts without considering other actors.** If two users like a post at nearly the same moment, each of their optimistic increments is locally correct but the two states will briefly disagree, and the eventual server total is authoritative. This is fine for like-counts (nobody audits them) but is a preview of the conflict problem this ladder tackles head-on later — don't reach for that machinery yet, just know it's coming.
- **Treating "optimistic" as "no error handling."** Every optimistic update needs a path for when the bet loses — that's not optional, it's the other half of the technique. This lesson shows the shape without dwelling on it; the next two lessons are entirely about doing it properly.
- **Applying optimism to genuinely low-probability or high-stakes mutations out of habit.** Not everything should be optimistic. "Delete my account," "charge this card," "publish this to 10,000 subscribers" are mutations where the wait is often the *right* choice, or where optimism needs to be paired with a grace window (covered later) rather than an instant, hard-to-reverse UI change.

## Terms used

- **Optimistic update** — updating local/UI state to the predicted result of a mutation before the server has confirmed it.
- **Pessimistic update** — the conventional pattern of waiting for the server's response before updating UI state; the baseline optimistic UI departs from.
- **Prediction function** — the pure, client-side logic that computes the expected post-mutation state from the current state and the action, without a network round-trip.
- **Pending state** — a UI flag distinguishing "shown because guessed" from "shown because confirmed"; used when the distinction matters to the user.
- **Round-trip** — the time from firing a request to receiving its response; the latency this whole technique exists to hide (see Lesson 1).
- **Temp ID** — a client-generated placeholder identifier for a not-yet-created record, used when the prediction needs an ID the server hasn't assigned yet (introduced briefly here, expanded in the Mutation Lifecycle and Offline Queueing lessons).

## Going deeper

- Read the source of a client-state library you already use (React Query's `onMutate`, SWR's `optimisticData`, Apollo's `optimisticResponse`) and find where it separates "the guess" from "the confirmed cache write." All three converge on the same three-piece shape described here, because the shape is forced by the problem, not by any one library's taste.
- Look at a few mutations in an app you use daily and try to sort them by the three properties (predictable / likely-to-succeed / cheap-to-undo). Notice how the apps you find "fast and pleasant" apply optimism heavily to the high-scoring mutations and rarely to the low-scoring ones — and how the apps that feel "laggy" often optimistically show things that shouldn't be, or pessimistically wait on things that should be instant.
- The next lesson (Mutation Lifecycle) formalizes the "later" half of this lesson's workflow — what "settle" and "reconcile" actually mean once the response comes back, including the subtlety of a temp ID being swapped for a real one mid-render.

## Check yourself

1. What are the three pieces every optimistic update is built from, and which one must never involve an `await` before the UI updates?
2. Why is "assume everything works and skip error handling" a misconception rather than a fair description of optimistic UI?
3. Name the three properties that make a mutation a good candidate for optimistic treatment, and give an example of a real mutation that fails at least one of them.
4. In the "like" artifact above, what specifically is *not* yet handled that later lessons will add?
5. Why does writing the prediction function as a pure, isolated function (rather than inline in the click handler) matter beyond just code style?

<details>
<summary>Answers</summary>

1. The prediction function, the apply (writing predicted state into UI state), and the background request. The apply must happen before the request's response is awaited — the network call runs concurrently, not as a gate.
2. Because the UI showing a confident guess doesn't remove the need to handle the case where the guess turns out wrong — it just moves *when* that handling happens (after the fact, via rollback/correction) rather than before (via a spinner and error message). Optimistic UI code typically has as much or more error-path logic than pessimistic code.
3. The client can compute the expected result (predictability), the operation is very likely to succeed, and being wrong is cheap to undo. A payment charge fails the "likely to succeed" and "cheap to undo" tests — declines are common and reversing a shown "payment successful" is costly and embarrassing.
4. Snapshot-based rollback on failure, pending/error visual states, idempotency keys, and handling for conflicting concurrent updates (e.g., another user liking at the same time) — the "revert to pre-click state" shown is a bare-minimum stand-in for the real rollback mechanism covered later.
5. It keeps the prediction logic testable without mocking network calls, keeps it reusable if the same mutation is triggered from multiple UI entry points, and — most importantly — keeps the "what do we predict" question cleanly separated from "how do we apply it" and "what do we do if it's wrong," which is exactly the separation the later lessons (lifecycle, rollback) build on top of.

</details>

## TL;DR

- An optimistic update writes the *predicted* result of a mutation into UI state immediately, then fires the real request in the background — collapsing the wait from the previous lesson to zero.
- It's built from three pieces: a pure prediction function, a synchronous apply of that prediction to UI state, and a background request that is not awaited before the UI updates.
- The technique is a bet, not a trick — it's worth doing when the mutation is predictable, likely to succeed, and cheap to correct if wrong.
- Awaiting the response before updating the UI, even without a spinner, is not optimistic UI — it's just optimistic UI's absence with a coat of paint.
- Optimism doesn't remove the need for error handling; it relocates it to after the fact (rollback), which is next-lesson territory.
- Not every mutation deserves this treatment — high-stakes, low-predictability, expensive-to-undo mutations (payments, account deletion) are exceptions worth naming explicitly, not defaults to fight against later.
- This lesson deliberately stops at "fire and assume success" — settle, reconcile, and rollback are the next two lessons, built directly on top of this shape.
