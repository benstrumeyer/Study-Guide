# Game Design & Genres: Tools

> The instruments a designer reaches for to see what a game is actually doing — before, during, and after the player touches it.

Game design has no compiler and no stack trace. The "tools" of this domain are not command-line utilities; they are the concrete instruments you use to turn a vague feeling ("this level drags," "the loot feels flat") into an observation you can act on. A staff-level designer is defined less by taste in the abstract than by fluency with these instruments — knowing which one answers which question, and reaching for it early instead of arguing from opinion. This guide assumes the vocabulary from [the concepts ladder](./concepts.md): core loop, MDA, game feel, reward schedules, economies, and genre conventions.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Paper / physical prototype | Is the *decision structure* interesting before any code exists? | The idea is a rules idea (economy, turn order, deckbuild), not a feel idea |
| Greybox / blockout | Does the *space and pacing* work with zero art to hide behind? | Level and encounter design, before any polish |
| Playable prototype (vertical slice) | Does the *core verb feel good* to run second-to-second? | Anything where feel is load-bearing — platformers, shooters, action |
| Moderated playtest (observed) | What do players actually *do*, versus what they say? | Any time you suspect the design and your intent have diverged |
| Telemetry / analytics funnel | *Where* and *when* do players stall, quit, or break the intended path, at scale? | After soft launch or in live games; large enough N to trust |
| Economy / balance spreadsheet | Do the *numbers* balance — do faucets and sinks net out over a session? | Progression curves, resource economies, difficulty tuning |
| MDA decomposition | *Which layer* is broken — mechanic, dynamic, or aesthetic? | When "it feels bad" but nobody can say why |
| Design pillars doc | Does this feature *belong* in this game at all? | Scope fights, feature creep, "cool but is it ours?" |

The through-line: prototypes answer *does this idea work*, playtests and telemetry answer *does it work for players*, spreadsheets answer *do the numbers hold*, and MDA plus pillars answer *where is the problem and should this even exist*. Reach for the cheapest tool that can kill the idea.

## Core tools, deeply

### The prototype (paper, greybox, and playable)

**What it is.** A prototype is the smallest playable version of an idea that can teach you something. It comes in three flavors that map to three different questions. A **paper prototype** — index cards, dice, a drawn board — isolates the *decision structure* of a rules-driven design; it exists because turn order, resource flow, and combo interactions can be felt and broken in an afternoon without writing a line of code. A **greybox** (or blockout) is a level built from untextured geometry; it isolates *space and pacing* so you judge the sightlines, the gating, and the rhythm of tension and release without art seducing or distracting you. A **playable prototype** — the "vertical slice" — is a thin but real build that isolates *game feel*: input response, the felt link between button and avatar, the juice on a single action.

**How a staff engineer actually uses it.** The tutorial framing is "build a prototype to test your idea." The real move is *building the prototype to kill the idea as fast as possible*. You do not prototype to confirm you are right; you prototype to find the cheapest disproof. That means you build the one part you are most afraid of first — the mechanic you secretly suspect isn't fun — not the part that's easy and gratifying. A senior designer greyboxes the boss arena before the tutorial, paper-prototypes the economy before the art bible, and refuses to add a second system until the first one survives contact with a real hand on the controls.

**Power move.** Prototype the *riskiest assumption in isolation*, stripped of everything else. If you doubt the core verb is fun, build a single room with the verb and nothing else — no progression, no story, no art. If people play that room for twenty minutes, you have a game. If they set it down in ninety seconds, no amount of content will rescue it, and you just saved a year.

**Blind spot.** A prototype cannot tell you about *endurance*. A loop that delights for ten minutes may rot at hour three; a reward schedule that feels generous in a slice becomes grind or inflation over a campaign. Prototypes are short by construction, so they systematically flatter designs that fail on the long arc — retention, economy inflation, mastery ceilings. For those, you need telemetry and longitudinal playtests, not a slice.

### The moderated playtest

**What it is.** A playtest is a session where a real player — ideally one who did not build the game — plays while you observe. The moderated variety means you are in the room (or on the call), watching hands and face, not just reading a survey afterward.

**How a staff engineer actually uses it.** The single hardest discipline in this tool is *shutting up*. Amateurs coach: "no, you can double-jump there," "you're supposed to go left." Every hint you give destroys the exact data you came for, because a shipped game will not have you sitting next to the player. The staff move is to watch *behavior* and distrust *stated preference*. Players are superb at reporting what they felt and terrible at diagnosing why or prescribing fixes — "make it faster" often means "I was bored," which might be a pacing problem, a feedback problem, or a difficulty problem. You treat the player as a sensor, not an engineer. You note the moment they hesitated, the moment they backtracked, the moment their thumb tensed — and you privately timestamp *the first frustration* and *the first delight*, because those two moments carry more signal than the whole exit interview.

**Power move.** Watch the player's hands and face, not the screen. The screen shows you what you already built; the hands show you confusion (a stuck-thumb pause), panic (frantic wrong inputs), and mastery (relaxed economy of motion). A five-second silent hesitation at a doorway tells you the signposting failed, and the player will never mention it because they don't remember it happened.

**Blind spot.** A playtest cannot give you a *base rate*. Five players in a room is a qualitative instrument — it surfaces the existence of problems, never their frequency. If one of five rage-quits at the boss, you do not know whether that is 20% of your audience or a fluke. Confusing "I watched it happen" with "this happens often" leads you to over-fix outliers. For prevalence, you need N in the thousands — which is telemetry's job.

### Telemetry and the analytics funnel

**What it is.** Telemetry is the instrumentation that logs what players do at scale — session length, level completion rates, where deaths cluster, where players quit, which items get used, how the economy actually flows across the whole population. A funnel is the specific view that shows attrition step by step: how many started the tutorial, finished it, reached level 2, returned on day 2, day 7, day 30.

**How a staff engineer actually uses it.** Telemetry answers *where and how often* with authority a playtest never can, but only if you instrumented the right events *before* you needed them. The senior move is to log the *decision points and the drop-offs*, not vanity totals. "Total playtime" is a number that feels good and tells you nothing; "percentage of players who abandon during the third encounter of level 4, and the median time-in-encounter before they quit" is a fix waiting to happen. You read funnels as cliffs: a sharp drop between two steps localizes the fault to whatever sits between them. And you always pair the quantitative cliff with a qualitative playtest of that exact spot — telemetry tells you *where* the wound is, observation tells you *why*.

**Power move.** Build a retention curve and stare at the *shape*, not the top-line number. A cliff at day 1 means onboarding or first-session feel; a slow bleed from day 7 to 30 means the long-term loop or economy runs dry; a spike of churn right after a specific unlock means that unlock trivialized the game. The location of the drop is the diagnosis.

**Blind spot.** Telemetry is blind to *counterfactuals and causes*. It shows you that players quit at encounter three; it cannot tell you whether they quit because it was too hard, too easy, too confusing, or because their bus arrived. It also silently drops the players who never showed up — you only measure the ones already inside the funnel, so it flatters designs with a narrow, self-selected audience. Numbers without an observed player next to them invite confident, wrong stories.

### The economy / balance spreadsheet

**What it is.** A spreadsheet (or equivalent model) that captures the game's numbers as a system: the sources and sinks of every resource, the faucets and drains that control flow, the difficulty curve plotted against expected player power, and the XP-to-level or cost-to-reward tables. It lets you see the economy as flow rather than as isolated values.

**How a staff engineer actually uses it.** The naive use is a table of numbers you tweak by hand. The real use is a *model of net flow over time*: for a representative session, does the player earn more currency than they spend? If sources exceed sinks, the economy inflates — money becomes meaningless, choices trivialize, and the late game turns hollow. The staff designer builds the spreadsheet so that changing one lever *recomputes the whole curve*, letting them ask "if I halve this drop rate, what does the hour-three balance look like?" without a week of playtesting. They tune specific levers — a drop rate, a single cost, one feedback coefficient — rather than rewriting whole systems, because systemic rewrites destroy the playtest data already gathered.

**Power move.** Model the *net faucet-minus-drain* across a full session and find where the curve crosses zero. An economy that is balanced at minute 10 and net-positive by minute 90 is an economy that will inflate and trivialize; the spreadsheet shows you the crossing point long before a player would feel it.

**Blind spot.** The spreadsheet cannot model *player behavior* — it assumes the "representative" player, and real players are degenerate optimizers who find the one grind loop, the one dominant purchase, the one exploit your model never contemplated. A spreadsheet that balances on paper routinely collapses when players refuse to play the average. It is a hypothesis generator, never a proof.

### MDA decomposition

**What it is.** MDA (Mechanics, Dynamics, Aesthetics) used not as theory but as a *diagnostic probe*: when a game feels wrong, you walk the three layers to localize which one is broken. Is the rule itself flawed (mechanics)? Does the runtime behavior drift from intention (dynamics)? Or is the target emotion simply misconceived (aesthetics)?

**How a staff engineer actually uses it.** MDA's real power is as a fault-localizer for the untraceable complaint "it's not fun." You reverse the arrow players experience: they feel the aesthetic, so you start there — *what were they supposed to feel, and what did they feel instead?* Then you drop a layer: which dynamic (emergent behavior) produced that wrong feeling? Then one more: which mechanic (rule) generates that dynamic? This turns a mood into a coordinate. A senior designer uses MDA to stop teams from fixing the wrong layer — patching a mechanic when the aesthetic target was wrong, or adding juice when the underlying dynamic is the problem.

**Power move.** When someone says "make it more fun," refuse the word and ask *which aesthetic* — challenge, fellowship, discovery, expression, sensation? Naming the target emotion converts an argument about taste into a design problem with a testable answer.

**Blind spot.** MDA localizes but does not prescribe. It tells you the fault lives in the dynamics layer; it does not tell you which of a hundred rule tweaks will fix it. And it is a language, not a measurement — two smart people can decompose the same game differently. It sharpens the conversation; it does not end it.

## Choosing under pressure

The wrong instrument wastes days. Here is the first reach for the situations that recur in this domain.

- **"This idea might not be fun at all."** Paper or single-room playable prototype *first*, built around the riskiest assumption. Do not spreadsheet, do not design levels, do not write a doc. Kill or confirm the core before anything is built on top of it.
- **"Players say it feels bad but I can't tell why."** MDA decomposition first, to localize the layer — then the matching instrument. Aesthetic mismatch is a design conversation; a dynamics problem needs an observed playtest of the specific moment; a mechanics/feel problem needs the playable slice and the game-feel checklist.
- **"Players are quitting and I don't know where."** Telemetry funnel first, to find the cliff and localize *where*. Then a moderated playtest of that exact spot to learn *why*. Never guess at the cause from the number alone.
- **"The late game feels hollow / the currency is worthless."** Economy spreadsheet first — model net faucet-minus-drain and find where it goes positive. This is almost always an inflation problem visible in the numbers long before you'd feel it, and thrashing individual prices without the model just moves the crossing point around.

## Setup that pays rent

The staff move is that the incident is not the time to add instrumentation. You build the observation apparatus *before* the design is under fire, because the questions you'll need to answer are predictable even when the answers aren't.

- **Instrument the decision points and drop-offs on day one.** Log level-enter, level-complete, death location, quit location, and every meaningful player choice from the first playable build — not when you're panicking about retention post-launch. Telemetry you didn't wire up is telemetry you don't have; you cannot retroactively observe the players who already left.
- **Write the design pillars before the features.** Two to four working constraints ("always reward curiosity," "no action should feel wasted") authored up front give you a cheap, fast answer to every future "should we add this?" A pillar is a decision made in advance so you don't relitigate scope in the heat of a deadline. Without them, every feature fight is fresh and taste-driven.
- **Build the economy spreadsheet as the design of record, not an afterthought.** If the numbers live only in code, every balance question requires a build-and-playtest cycle. If they live in a model that recomputes the whole curve from any lever, you answer balance questions in minutes and only playtest to confirm.
- **Establish a repeatable playtest protocol early.** Decide in advance where you'll sit, that you won't coach, what you'll timestamp (first frustration, first delight), and how you'll capture it. A protocol you designed calmly produces clean data; a playtest improvised the week before a milestone produces anecdotes you'll misremember.
- **Keep a greybox pipeline warm.** The ability to block out a new space in untextured geometry *fast* is what lets you test pacing and layout before art commits. Teams that can only test levels once they're pretty test them too late to change anything cheaply.

The pattern across all five: the cheapest moment to add an instrument is before you need it, and the most expensive moment is the incident itself. See [the debugging playbook](./debug.md) for how you actually wield these instruments when a design is visibly failing, and [the concepts ladder](./concepts.md) for the vocabulary underneath every tool here.
