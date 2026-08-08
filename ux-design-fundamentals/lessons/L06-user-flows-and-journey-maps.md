# L06 — Map User Flows and Journeys to Find the Friction

> **Two maps, two questions**: the user flow tells you what the system must build; the journey map tells you where the human falls apart.

**Tier:** Intermediate  ·  **Lesson handle:** For one task: a user flow with the happy path plus at least three branches (error, empty, interruption) and a one-row journey map (stages, emotion, friction) with the highest-friction moment circled and its design implication named.

---

## Intuition

Think about a city subway map. It shows you every line, every station, every transfer point, every branch to a different terminus. You can read the map and know — with certainty — that if you take Line 3 northbound and miss the transfer at Central, you end up somewhere you did not intend. The map does not assume you will catch the transfer. It shows the consequence of not catching it. That is a user flow: a precise blueprint of every screen, every decision fork, every alternate route, including the ones that end in "you are now lost." It is a buildable document. An engineer can look at a well-drawn user flow and know exactly what screens to build, what decision logic to code, and what states to handle.

Now imagine the traveler using that subway, not the map. She woke up late. She is anxious because she has a job interview in forty minutes. She used the app to figure out which train to take, and the app showed her the trip in four minutes — but did not tell her the entrance she needed was on the other side of the block. She found the platform, got on the right train, made the transfer on autopilot, arrived with three minutes to spare, and walked into the interview with her heart still pounding. The subway worked. The traveler's experience was not smooth.

That is a journey map: the wider emotional arc that surrounds and includes the product, from the moment the need arose to the moment it was resolved. It captures motivation, feeling, context, and the moments before and after touching your interface. The subway system itself was functional. The friction was in the gap between the app's representation of the trip and the physical reality of getting from street level to platform.

Engineers who only think about the subway map — the system's internal mechanics — tend to ship flows that work in theory and fail in practice. Engineers who only think about the traveler's emotional arc tend to produce vague insight ("she was stressed") with no actionable fix. You need both maps, held simultaneously, used for different questions. This lesson is about knowing which map to pick up and how to draw it well enough to be useful.

---

## What's actually happening

### The user flow: a blueprint the team can build from

A user flow is a diagram that traces the path a user takes through a product to accomplish a specific task. It is concrete enough that a developer, a QA engineer, and a designer can all look at the same diagram and agree on what needs to exist.

The vocabulary is small: a rectangle is a screen or state; a diamond is a decision point; an arrow shows movement from one state to the next; a label on the arrow describes the action that causes the movement. That is essentially it. The power is not in the notation — it is in what the notation forces you to make explicit.

Every decision diamond has at least two exits. "Does the user have an account?" has two branches: yes and no. "Did the payment succeed?" has two branches: yes and no, and possibly a third — the payment processor timed out. Each of those branches leads somewhere, and "somewhere" has to be a real screen with real content, not a shrug.

**The happy path is the trap.** The happy path is the sequence of steps a user takes when everything goes right: they have an account, they remember their password, their card works, the server responds quickly, the data they want exists. It is the path product teams draw in the first sprint planning meeting. It is also the path that receives ninety percent of the design attention and about sixty percent of the actual traffic — because a meaningful fraction of your users are not on the happy path at any given moment.

The branches that kill products are:

**Error states.** What happens when the user enters an email address that is already registered? What happens when the upload fails halfway through? What happens when the search returns zero results — not "no results for this query" but the generic server error that nobody designed? Error states that were not designed still appear. They appear in the default browser styling, or in a raw JSON dump, or in a white screen with a spinning indicator that never resolves. Undesigned error states are designed by accident.

**Empty states.** What does a new user see when they land on a dashboard that has no data yet? What does a feed look like when the user has not followed anyone? What does a document list look like on day one? Empty states are the first impression for new users, and they are routinely forgotten until someone demos the product to a prospect and the screen is just... blank. Empty states are design opportunities — they can onboard, educate, and motivate — but only if someone planned them.

**Interruption states.** The user starts the checkout flow, gets a phone call, closes the tab, comes back two hours later. Where are they? Is their cart still there? Has the session expired? Did the address they entered persist? Interruption states are especially treacherous in multi-step flows because the team designed the flow as a linear sequence and did not think about what state is persisted and what is not.

**Unauthenticated forks.** This is the "what if they don't have an account yet" fork that gets discovered in production. A user sees a shared link to a specific piece of content. They click it. They do not have an account. The app shows them... the login screen, with no path back to the content they were trying to reach. After they sign up, they land on the empty dashboard. The content they wanted is gone from their view. This is not a hypothetical. It is one of the most common post-launch bugs because the team drew the flow starting from the logged-in state and never asked what happens when the entry point is a direct link.

```mermaid
flowchart TD
    A[Entry point] --> B{"Has an account?"}
    B -->|Yes| C[Login screen]
    B -->|No| D[Sign-up screen]
    C --> E{"Credentials correct?"}
    E -->|Yes| F[Dashboard]
    E -->|No| G["Error: incorrect password"]
    D --> H{"Form submitted?"}
    H -->|Valid| I[Account created]
    H -->|Invalid - blank name| J["Inline error: name required"]
    H -->|User navigates away| K["Interruption - is the draft saved?"]
    I --> L{"Project has content?"}
    L -->|No| M["Empty state: add your first item"]
    L -->|Yes| F
```
*The happy path is one line through this diagram — the other branches are the ones production traffic actually hits.*

Drawing a user flow well means forcing every branch into existence on paper before it appears in production.

**The zoom level of a user flow** can vary. You can draw a macro flow — the overall navigation structure of the whole product, where each node is a major section. You can draw a micro flow — every screen and micro-interaction within a single feature, where each node is a specific UI state. Most useful flows live at the task level: one flow per meaningful task a user is trying to accomplish, detailed enough to show all branches, not so detailed that it includes every animation state.

### The journey map: the felt experience before and after

A journey map is a structured narrative of a user's experience across time, from before they touch the product to after they have finished. It typically takes the form of a horizontal timeline divided into stages, with rows below tracking: what the user is doing, what they are thinking, what they are feeling, and what the pain points and opportunities are.

The key shift from a user flow is that a journey map extends beyond the product boundaries. A user flow starts at "user opens the app." A journey map might start at "user realizes they have a problem that the app might solve." Those are different starting points, and the gap between them often contains important friction — confusion about whether the product does what they need, distrust that has to be overcome before they even sign up, expectations set by a marketing page that the product does not match.

Journey maps are calibrated to the research from Rung 5: the personas, the job stories, the real behavioral data from your interviews and usability tests. A journey map drawn without grounding in actual user research is a team writing a story about themselves. It will feel insightful in the workshop and be useless as a design constraint.

**What journey maps are actually for.** They are not, primarily, a design output. They are a shared-understanding tool. When product, engineering, design, and support are all looking at the same journey map and all agree that "the moment after the user creates an account but before they have done anything meaningful" is where momentum dies, they are aligned on the problem. That alignment is what makes the follow-on design work tractable. Without it, each team member is optimizing for a different moment.

Journey maps also reveal cross-functional friction — moments where the problem is not the UI but the email sequence, or not the product but the sales process, or not the feature but the documentation. These are moments a user flow will never show because a user flow only covers what happens inside the interface.

**The emotional arc is the signal.** If you track user emotion across a journey and the line is flat, you probably mapped an ideal rather than a real experience, or you did not ask good enough questions in your research. Real users have real emotional variation. They feel relieved when something is easier than expected. They feel frustrated when they have to repeat themselves. They feel anxious when they cannot tell if an action worked. The places where the emotional line drops — where confident becomes confused, or satisfied becomes frustrated — are the locations of friction.

### Choosing the right tool for the question

If the question is "what screens do we need to build and what are all the states?" — draw a user flow. It produces a buildable specification.

If the question is "where in the overall experience is the user losing motivation, getting confused, or abandoning the task?" — draw a journey map. It produces a diagnosis.

If you are doing both, do the journey map first to identify the zone of highest friction, then draw a detailed user flow for that zone to figure out exactly what to build differently.

Using a journey map to answer a buildable-spec question gives you beautiful wall art that does not translate to stories. Using a user flow to answer an emotional-experience question gives you a correct diagram of a frustrating experience.

### Friction points tie back to fixable decisions

"The UX is bad" is not a friction point. It is a complaint. A friction point is specific: "Users on mobile who attempt to attach a file from Google Drive encounter a permissions screen they do not recognize and abandon the upload." That is observable, locatable in the flow, and fixable. It names what the user was doing, where they were, and what caused the drop.

The discipline of tying friction to a specific moment in the flow is what makes journey maps useful rather than decorative. Every friction point on a journey map should be traceable to either: a specific screen state that needs redesigning, a missing state that needs creating, a cross-functional process that needs changing, or an expectation set upstream that the product cannot meet.

When a journey map produces friction points that cannot be connected to a fixable decision, it means the map is too abstract. Go lower. Find the specific moment. Name what the user sees, what they try to do, and what actually happens.

### Spectrum: from a single interaction to a multi-day journey

Not all flows and maps operate at the same time scale.

A micro flow might cover thirty seconds of interaction — filling out a single form. A task-level flow might cover five minutes — the full checkout sequence. A macro flow might cover an onboarding journey that takes a new user from signup to their first successful use of the core feature, which might span days with asynchronous steps (receiving an email, coming back to the app, completing a setup step they skipped).

A moment-level journey might map what happens in the five minutes before and after a specific interaction. A session-level journey might map one visit to the product. A lifecycle journey might map the user's relationship with the product over months — from acquisition through activation, habitual use, and eventual churn.

Choose the zoom level based on where the problem is. If users are abandoning a specific form, zoom in. If users are signing up and then never coming back, you need the activation journey, which spans days. Mapping at the wrong zoom level is a pitfall covered below.

---

## The workflow (copy this)

**Step 1: Pick one task and name it precisely.**
Not "onboarding" — too large. Not "clicking the button" — too small. Something like: "A new user completes their first project setup after signing up." That scope is drawable in one session and buildable in one sprint.

**Step 2: Draw the happy path end-to-end.**
Start from the user's entry point (not "logged-in dashboard" — where do they actually start?). Draw every screen in sequence. Use rectangles for screens, diamonds for decisions, arrows for actions. Stop when the user has completed the task successfully.

**Step 3: Force out the branches.**
At every decision diamond, ask: what if the answer is no? What if this fails? What if the data does not exist? Generate the full branch list:
- Error state: what if the action fails?
- Empty state: what if there is no data to show?
- Interruption state: what if the user leaves and comes back?
- Unauthenticated state: what if they are not logged in when they hit this screen?
- Edge case: what if the data is malformed, too long, missing a required field?

For each branch: draw where it goes. If you cannot draw it because the screen does not exist yet, that is a design gap. Mark it explicitly.

**Step 4: Review for missing states.**
Walk the flow with a skeptical eye. Look for: diamonds with only one exit; arrows pointing to a screen labeled "TBD" or "same as above"; any path that ends without a clear next step for the user.

**Step 5: Zoom out to the journey.**
Write the task as a journey:
- What was the user doing before they opened the product? What triggered this task?
- What stages does the task go through? (Awareness → Discovery → Setup → First Use → Success/Abandonment)
- At each stage: what is the user doing, thinking, and feeling?
- At each stage: what are the pain points?

You do not need a large diagram for this. A single row in a table is enough to start.

**Step 6: Mark emotion and friction.**
Go stage by stage through the journey. Assign a rough emotional valence: confident, neutral, uncertain, frustrated, relieved. Mark each friction point with its cause and its consequence ("user does not know if their save worked → uncertainty → extra clicks to verify").

**Step 7: Circle the worst moment.**
Find the single stage or moment in the journey where emotion drops furthest or where friction is highest. This is your design priority. Name it explicitly: "Highest friction: [stage name] — [what happens] — [why it matters]."

**Step 8: Name the design implication.**
For the worst moment: what would have to change about the interface, the copy, the flow, or the surrounding process to reduce that friction? This is the output that connects the map to the next sprint.

---

## Produce the artifact

### User flow conventions

```
[ Screen / State ]          — rectangle, named specifically
< Decision >                — diamond, phrased as a yes/no question
 --> [action label]         — arrow, labeled with the user action that causes movement
 ✗ Error branch             — marked visually (red or dashed line)
 ∅ Empty state branch       — marked visually (dashed line)
 ⚡ Interruption state       — marked visually (lightning bolt or note)
 🔒 Unauthenticated fork    — marked visually (lock icon or note)
```

Minimum viable flow structure:

```
[Entry Point: e.g., Marketing page / Shared link / Direct navigation]
        |
        v
< User has account? >
   YES ──────────────────────────────────────> [Login Screen]
   NO                                                |
    |                                               v
    v                                     < Credentials correct? >
[Sign-up Screen]                             YES ──> [Authenticated: Dashboard]
    |                                        NO ──> [Error: "Incorrect password" + reset link]
    v
< Email already registered? >
   YES ──> [Error: "Account exists" + link to login]
   NO
    |
    v
[Email verification sent]
    |
    v
< User clicks verification link? >
   YES ──> [Account confirmed → Redirect to onboarding Step 1]
   NO (link expires) ──> [Error: "Link expired" + resend option]
    |
    v
[Onboarding Step 1: Name your first project]
    |
    v
< User submits form? >
   YES (valid) ──────────────────────────────> [Project created → Step 2]
   YES (invalid: name blank) ──────────────> [Inline error: "Project name required"]
   NO (user navigates away) ──────────────> [Interruption: draft saved? banner on return?]
    |
    v
[Step 2 ... continues]
    |
    v
[Task complete: First project setup done]
    |
    v
∅ Empty state: Project exists but has no content yet
   → [Empty state screen: "Add your first item" CTA]
```

### Journey map row template

Copy this table for each persona / task pair:

```
| Stage           | Trigger           | Aware / Considering | Setup / Onboarding | First Use       | Outcome         |
|-----------------|-------------------|---------------------|--------------------|-----------------|-----------------|
| User is doing   | Googling the      | Reading landing     | Completing sign-up | Running first   | Checking if     |
|                 | problem           | page, reading reviews | and onboarding   | real task       | result is right |
| User is thinking| "Does anything    | "Does this do       | "How long will     | "Is this faster | "Did it work?   |
|                 | solve this?"      | what I need?"       | this take?"        | than before?"   | Can I trust it?"|
| Emotion         | Frustrated (−−)   | Uncertain (−)       | Impatient (−)      | Focused (0)     | Relieved (+) or |
|                 |                   |                     |                    |                 | Confused (−−)   |
| Friction        | Can't find        | Value prop unclear  | Required fields    | —               | No confirmation |
|                 | relevant info     | for their use case  | feel excessive     |                 | of success      |
| Opportunity     | SEO + clear       | Use-case-specific   | Progressive        | —               | Clear success   |
|                 | problem framing   | landing pages       | disclosure         |                 | state + next step|
```

**Highest friction moment (circle this):** [Stage name] — [specific friction] — [design implication]

Example: "Setup / Onboarding — User is asked for billing info before seeing any value — implication: move billing to after first successful use, not before."

---

## Pitfalls

**Pitfall 1: Only drawing the happy path.**
The tell: your flow diagram has no diamonds with more than one exit, or every branch leads back to the main path immediately with no error or empty states shown.
Fix: After drawing the happy path, go back to every decision diamond and ask "what if the answer is no, fail, or missing?" until every branch is accounted for. If a branch leads to a screen that doesn't exist yet, mark it explicitly as a design gap — that is the most valuable thing the flow told you.

**Pitfall 2: Forgetting empty and error states.**
The tell: your flow shows what happens when the user has data and everything works, but has no nodes for "no results," "load failed," "form invalid," or "new user with no history."
Fix: Add a checklist to your flow review: for every screen, ask: (a) what does this look like with zero data? (b) what does this look like if the action fails? If you cannot answer both questions, the screen is underdesigned. Empty and error states are not edge cases — they are guaranteed to appear.

**Pitfall 3: Confusing a flow with a journey.**
The tell: your "journey map" is a list of screens with emotion labels, or your "user flow" includes stages like "user feels overwhelmed" without a specific screen attached.
Fix: Keep the artifacts separated by their purpose. A user flow answers "what does the system need to build?" — it is screen-level and precise. A journey map answers "where does the human experience friction?" — it is stage-level and emotional. Use both, but do not mix their vocabularies. A flow that tries to carry emotional nuance gets vague. A journey map that tries to carry screen specificity gets unreadable.

**Pitfall 4: Mapping at the wrong zoom level.**
The tell: you drew a multi-month lifecycle journey to answer "why do users drop off the signup form," or you drew a micro flow of a single button interaction to answer "why do users churn after week two."
Fix: Match zoom level to problem scope. Abandonment on a specific form → task-level flow of that form. Poor retention across the first week → activation-level journey spanning day 0 through day 7. Ask yourself: what time window contains the problem? Start there.

**Pitfall 5: Journey maps with no friction insight.**
The tell: your journey map describes what happens at each stage accurately but all friction points are labeled "could be better" or the emotion line is flat and mostly positive.
Fix: A journey map that doesn't make anyone uncomfortable hasn't found the real friction. Go back to your research: where did users actually struggle in your usability tests? Where did interviewees use words like "confusing," "annoying," "I had to," "I didn't know"? Pull those quotes directly into the friction row. If your research does not have that signal, you need more research before the map is useful.

**Pitfall 6: Mapping the ideal path instead of the real one.**
The tell: the flow or journey map was drawn by the product team in a workshop without reference to research, and it represents the path the team hopes users will take.
Fix: Ground every stage and branch in observed behavior. Where do your analytics show drop-off? What did users do in usability tests that surprised you? What did support tickets tell you about where users get stuck? A map of the ideal experience is a fantasy document. A map of the real experience, with all its ugly branches and friction, is a design tool.

---

## Terms used

- **User flow** — A diagram tracing the concrete, screen-by-screen path a user takes through a product to complete a specific task, including all decision forks and alternate branches. It is precise enough to serve as a buildable specification.

- **Journey map** — A structured narrative of a user's experience across time, extending beyond the product boundary to include what triggers the need, the emotional arc across stages, and what happens after the task is done. Used to locate where motivation or momentum fails.

- **Happy path** — The sequence of steps a user follows when every precondition is met and every action succeeds. It is the path that receives the most design attention but does not represent all users at all times.

- **Error state** — The screen or interface state shown when an action fails or a system error occurs (for example: form validation failure, network error, server timeout). Undesigned error states are designed by accident.

- **Empty state** — The screen or interface state shown when no data exists yet — for example, a new user's dashboard before they have created any content. Empty states are frequently overlooked and are often the first experience a new user sees.

- **Edge case** — A situation that falls outside the normal or expected flow — unusual input, an unexpected sequence of actions, or a combination of conditions the team did not design for explicitly. Edge cases are where unhandled branches live.

- **Friction point** — A specific, locatable moment in a flow or journey where a user's progress slows, stops, or reverses — caused by confusion, an obstacle, or a mismatch between expectation and reality. A friction point is only useful as a design artifact if it is specific enough to be traceable to a fixable decision.

- **Drop-off** — The point at which a user abandons a flow or journey before completing the intended task. Drop-off is observable in analytics and is often the first signal that a branch is broken or a friction point is severe.

- **Touchpoint** — Any moment of contact between the user and the product or organization — a screen, an email, a notification, a support interaction. Journey maps track touchpoints across the full experience, including those outside the product's direct interface.

---

## Going deeper

**Read:** For further grounding in user flows, any project management or product design resource covering task analysis and state diagrams will reinforce the notation. For journey maps, Adaptive Path's original writing on experience mapping is the foundational reference — search for their "Guide to Experience Mapping."

**Practice:** Take any feature you built or are currently building. Draw the full user flow from scratch — entry point through completion — including at least four branches (error, empty, unauthenticated, interruption). Count the states you did not know existed until you drew it. Then write a one-row journey map for the same feature: what was the user doing before they needed this feature, what stages does it pass through, and where does their emotional line drop?

**Bridge to Rung 7:** Once you know where friction lives in your flows and journeys, the next question is almost always structural: the user is ending up in the wrong place because the product is not organized around how they think about their work. Rung 7 — Information Architecture and Navigation — picks up here. You have identified the flow; now you need to understand how users categorize and label the things the flow moves through. Card sorting and tree testing are the tools that tell you whether the structure of your product matches the structure in your users' heads. The flow shows you the path. IA determines whether the terrain makes that path navigable.
