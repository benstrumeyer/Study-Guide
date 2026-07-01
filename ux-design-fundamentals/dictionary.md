# UX Design Fundamentals — User-Centered Design for Engineers Who Make UX Calls — Dictionary

Every term used across the ten lessons of this guide, defined in plain English in roughly alphabetical order.

---

- **Accessibility**: The degree to which a product can be used by people with a wide range of abilities, including those with visual, motor, auditory, or cognitive differences. Accessibility is not a checklist bolt-on; it is a quality dimension of usability that affects a larger portion of your users than you expect.

- **Aesthetics**: How a product looks, feels, and sounds — its visual polish, motion, and sensory quality. Aesthetics influence first impressions and emotional trust, but they are distinct from usability and utility; a beautiful interface that is confusing is still a bad interface.

- **Affordance**: A property of an object or interface element that signals how it can be used. A raised button looks pressable; an underlined word looks clickable. When affordances are absent or misleading, users either miss controls or click things that do nothing.

- **Analysis paralysis**: The state of collecting so much research or generating so many options that the team stops making decisions. It usually signals that success criteria are undefined or that the team is afraid of being wrong rather than eager to find out quickly.

- **Assumption**: A belief the team is treating as true without direct evidence. Every product decision rests on assumptions; the UX discipline is largely about naming them, ranking them by risk, and testing the riskiest ones before committing to build.

- **Build-measure-learn loop**: The core cycle of validated learning: build the smallest thing that can teach you something, expose it to real users, measure what happens, and use that to update your beliefs before the next build. The goal is to shrink each loop, not to execute it perfectly.

- **Card sort (open and closed)**: A research method where participants group labeled cards into categories. In an open card sort participants name the categories themselves, revealing their mental model; in a closed card sort categories are pre-defined and participants assign cards to them, testing whether an existing structure makes sense.

- **Consistency and standards**: Nielsen heuristic #4. Users should not have to wonder whether different words, situations, or actions mean the same thing. Following platform conventions and using consistent language reduces the cognitive load of learning your product.

- **Convergent thinking**: The phase of a design process where the team narrows many possibilities down to one direction. Convergent thinking is analytical and selective; it naturally follows a divergent phase and produces a concrete decision or artifact.

- **Curse of knowledge**: The cognitive bias where someone who understands a system deeply can no longer imagine what it is like not to understand it. It is one of the primary reasons engineers and product people make interface decisions that confuse real users — they cannot feel the confusion.

- **Definition of done**: An agreed list of conditions a feature must meet before it is considered complete. Including user-behavior criteria (e.g., "representative users complete the task without assistance in under two minutes") in the definition of done is how UX thinking gets enforced at the point of shipping.

- **Demand characteristics**: The tendency of research participants to behave the way they think the researcher wants them to, rather than how they actually would in real life. Leading questions, observer reactions, and over-explaining the purpose of a study all increase demand characteristics and corrupt findings.

- **Design ops**: The practice of treating design workflows, tooling, and team processes as infrastructure worth optimizing. Design ops reduces friction in how a team does UX work — file organization, component libraries, research repositories, handoff conventions — so designers and engineers spend time on problems rather than process.

- **Discovery**: The phase of work focused on understanding a problem space before committing to a solution. Discovery produces evidence about who users are, what jobs they are trying to do, and where current experiences fail — so that the team builds the right thing, not just any thing.

- **Divergent thinking**: The phase of a design process where the team generates many possible directions without immediately judging them. Divergent thinking is expansive and exploratory; premature convergence kills it, which is why critique should be withheld until options are on the table.

- **Double-diamond**: A model of the design process with four phases — Discover, Define, Develop, Deliver — organized into two diamonds. The first diamond expands to understand the problem space then converges on a clear problem definition; the second expands into solution options then converges on a deliverable. It visualizes why good design requires two separate diverge-then-converge cycles, not one.

- **Drop-off**: The point in a flow where a measurable percentage of users abandon the task without completing it. High drop-off at a specific step is a signal that the interface, the ask, or the context at that step is creating more friction than the user is willing to tolerate.

- **Edge case**: A user situation, input, or path that falls outside the typical scenario. Edge cases matter because they reveal brittleness in a design, and because the users most dependent on your product — power users, accessibility users, users in unusual contexts — are often the ones who hit them most.

- **Empty state**: The state of an interface when there is no content to display yet — a new account with no data, a search with no results, an inbox after every email is processed. Empty states are often overlooked and are a major source of confusion for new users; they need to explain why nothing is there and what to do next.

- **Error prevention**: Nielsen heuristic #5. Good design eliminates or reduces the conditions that lead to user mistakes in the first place, rather than relying on error messages after the fact. Confirmation dialogs, constraints, and clear affordances all serve error prevention.

- **Error state**: The state of an interface when something has gone wrong — a failed submission, a network error, an invalid input. Error states should tell the user what happened, why, and what they can do about it, in language that does not blame them.

- **Fake-door (painted-door) test**: A technique for testing demand before building a feature by placing a real-looking entry point — a button, a menu item, a signup form — that leads to a "coming soon" message or waitlist. The click rate tells you whether users actually want the thing, without the cost of building it.

- **Falsifiable**: A claim or hypothesis is falsifiable if a real-world test could prove it wrong. UX assumptions need to be stated as falsifiable hypotheses — "users will complete checkout in under three minutes without assistance" — so that a test either confirms or kills them.

- **Feature request**: A user's proposed solution to a problem they have. Feature requests are clues, not directives; the job of the UX-minded engineer is to probe behind the request for the underlying goal, because that goal may be addressable with a simpler or entirely different solution.

- **Fidelity (low and high)**: The degree of visual and interactive polish in a design artifact. Low-fidelity artifacts (rough sketches, blocky wireframes) are fast to make and easy to critique because they signal "this is not final." High-fidelity artifacts (pixel-perfect mockups, coded prototypes) are appropriate when the question being tested depends on visual detail or real interaction.

- **Finding**: A concrete, evidence-backed observation from research. A finding is not an opinion or a recommendation; it is a statement of what was observed — "four of five participants did not notice the confirmation button" — from which recommendations can be drawn.

- **Five-user rule**: The observation, popularized by Jakob Nielsen, that five representative users in a usability test will surface roughly eighty percent of a product's major usability problems. It is a practical heuristic for justifying small, fast, cheap tests rather than large, slow, expensive ones.

- **Findability**: The degree to which a user can locate a piece of content or a feature within a product. Findability is the practical output of information architecture and navigation design; you can have a perfect taxonomy that users still cannot navigate if the labels do not match their vocabulary.

- **Flexibility and efficiency of use**: Nielsen heuristic #7. Interfaces should serve both novice and expert users — providing shortcuts, accelerators, and customization options that allow frequent users to move faster without burdening first-time users with complexity.

- **Friction point**: Any moment in a user flow where progress becomes harder than it needs to be. Friction can be cognitive (confusing label), physical (too many taps), emotional (anxiety-inducing copy), or structural (a required field for information the user does not have on hand).

- **Goal**: What the user ultimately wants to achieve — the underlying reason they showed up. Goals are durable ("I want to stay on top of my finances") and often go unstated. Tasks are the steps users take to pursue a goal, but the task steps may change while the goal stays constant.

- **Hallway (guerrilla) testing**: An informal, fast usability test conducted with whoever is conveniently available — colleagues, strangers in a coffee shop, people passing in a hallway. It is less rigorous than a formal usability test but far better than no test, and useful for catching gross usability failures quickly and cheaply.

- **Happy path**: The ideal flow a user takes when everything goes right and no errors occur. Designing only the happy path is one of the most common ways products ship with broken experiences; real users constantly deviate, make mistakes, or arrive with unusual circumstances.

- **Heuristic evaluation**: A structured expert review of an interface against a set of established usability principles (heuristics). It is not a substitute for testing with real users but is a cheap, fast way to catch a category of well-understood problems before a study.

- **Hypothetical question**: A question that asks users what they would do or how they would feel in an imagined situation ("If we built X, would you use it?"). Hypothetical questions produce unreliable data because people are poor predictors of their own future behavior; past-behavior questions are almost always more informative.

- **Inclusive design**: A design approach that considers the full range of human diversity — ability, language, culture, age, gender — from the start, rather than retrofitting accommodations after the fact. Inclusive design often produces solutions that are better for everyone, not just the people it was explicitly designed to include.

- **Information architecture (IA)**: The structure, organization, and labeling of content and functionality within a product. IA determines what things are called, how they are grouped, and what is considered a subcategory of what — all of which should reflect how users think, not how the system is built internally.

- **Job story**: A sentence structure for capturing a user need in the jobs-to-be-done framework, taking the form "When [situation], I want to [motivation], so I can [outcome]." Job stories focus on the circumstances and motivations that drive behavior rather than on demographic attributes.

- **Jobs-to-be-done (JTBD)**: A framework that describes user needs as jobs users are "hiring" a product to do for them. The insight is that people buy products to make progress in their lives, and understanding the job — including its functional, social, and emotional dimensions — produces more durable design direction than demographic personas alone.

- **Journey map**: A visualization of the user's experience across an entire process — often spanning multiple touchpoints, channels, and time periods — including their actions, thoughts, and emotions at each stage. Journey maps are wider than user flows; they surface emotional highs and lows and moments where the product context is only part of what is happening.

- **Labeling**: The words chosen to name navigation items, categories, buttons, and interface elements. Labeling is one of the most impactful and most underestimated IA decisions; using internal jargon or system-centric terms instead of user vocabulary is one of the most consistent sources of findability failures.

- **Leading question**: A question that contains or implies the expected answer, nudging the participant toward a particular response. Leading questions corrupt research by generating demand characteristics rather than real observations ("Did you find it easy to use?" is a leading question; "Walk me through what happened when you got to that screen" is not).

- **Learning velocity**: The rate at which a team is converting assumptions into confirmed or refuted beliefs. High learning velocity means the team is running cheap, fast tests frequently; low learning velocity often means the team is building for months before getting feedback, which is expensive when assumptions turn out to be wrong.

- **Match between system and real world**: Nielsen heuristic #2. The interface should speak the user's language — using words, phrases, and concepts familiar to the user rather than system-oriented terminology. Information should appear in a natural and logical order that mirrors how users think about the task.

- **Mental model**: The user's internal understanding of how something works — built from prior experience, analogy, and observation. Mental models are often incomplete or wrong relative to how a system actually works, but they are real and drive behavior; good design meets users' mental models rather than forcing users to learn a new one.

- **Mockup**: A high-fidelity static visual representation of an interface, typically pixel-accurate and showing real content, colors, and typography, but not interactive. Mockups are appropriate for communicating visual design decisions to developers or stakeholders, but are often too expensive to produce before major UX questions are answered.

- **Moderated testing**: A usability test conducted with a facilitator present, either in person or remotely. The facilitator can ask follow-up questions, clarify (without leading), and observe non-verbal signals, making moderated testing richer than unmoderated testing but slower and more expensive to run at scale.

- **Navigation**: The system of controls and cues that allow users to move through a product — menus, tabs, breadcrumbs, back buttons, search. Navigation is the surface expression of information architecture; the IA can be sound while the navigation fails if labels are wrong or controls are not visible.

- **Nielsen's ten heuristics**: A widely used set of ten usability principles articulated by Jakob Nielsen, covering topics such as visibility of system status, error prevention, and consistency. They serve as the evaluation framework for heuristic evaluation and as a vocabulary for naming usability problems.

- **Open question**: A question that cannot be answered with yes or no and invites the participant to explain in their own words. Open questions in user research — "Tell me about the last time you…" — reveal how users think, what they prioritize, and what language they use, rather than confirming or denying the researcher's framing.

- **Outcome vs. output**: Output is what you ship (a feature, a screen, a flow); outcome is the change in user behavior or business metric that results. UX-mature teams measure success by outcomes — did users actually accomplish their goals more successfully? — rather than by whether the output was delivered on time.

- **Paper prototype**: A low-fidelity prototype made from hand-drawn or printed paper screens, used to test flows and concepts before any digital implementation. Paper prototypes are extremely cheap to create and modify, making them ideal for early exploratory testing where the design direction is still open.

- **Past-behavior question**: A question that asks about something the participant has actually done, not what they imagine they would do. Past-behavior questions ("Tell me about the last time you tried to…") produce more reliable data than hypothetical questions because memory of real experience is more accurate than prediction of future behavior.

- **Persona**: A composite representation of a user segment, built from real research, that gives a team a shared, concrete reference point when making design decisions. Personas are useful precisely because they are grounded in observed behavior and needs, not demographic assumptions; an ungrounded persona is a proto-persona.

- **Person-in-a-moment**: A framing that treats the user not as a fixed demographic profile but as a specific person in a specific situation at a specific point in time. The same person has different needs, tolerances, and mental states depending on context — stressed vs. relaxed, mobile vs. desktop, first use vs. expert.

- **Probe**: A follow-up question or prompt used in an interview to dig beneath a surface answer. Probes push for specifics — "Can you tell me more about that?", "What did you do next?", "Why did that matter?" — and are the primary tool for moving past rehearsed opinions to real experience.

- **Problem space**: The territory of user needs, constraints, and contexts that a team is trying to understand before designing. Working in the problem space means asking "what is actually hard for people and why?" rather than "what should we build?" Problem space work feeds into solution space work.

- **Prototype**: A representation of a design that can be interacted with — ranging from paper prototypes and clickable wireframes to coded proofs of concept — used to test ideas before committing to full implementation. The key word is "test"; a prototype is a learning tool, not a deliverable.

- **Recognition rather than recall**: Nielsen heuristic #6. Interfaces should make options, objects, and actions visible and recognizable rather than requiring users to remember information from one part of the interface to use in another. Menus that surface choices are better than blank fields that require users to know what to type.

- **Representative user**: A person who closely matches the actual population of users for whom a product is designed — in terms of domain knowledge, task familiarity, technical literacy, and context. Testing with non-representative users (such as colleagues) produces misleading results because the wrong skill set and mental model is being tested.

- **Riskiest-assumption test**: The practice of explicitly naming the single assumption whose failure would most undermine the value of what you are building, and designing the cheapest possible test that could falsify it. Running riskiest-assumption tests before engineering commits to a sprint is how UX thinking prevents expensive pivots.

- **Segment**: A subset of users who share meaningfully similar characteristics, needs, or behaviors. Segmentation is the analytical step before persona creation; it groups research participants in ways that reveal distinct design requirements rather than averaging everyone into a single blurry user.

- **Severity rating**: A score assigned to a usability problem during heuristic evaluation or test synthesis, typically combining the frequency of the problem with its impact on task completion and the difficulty of users recovering from it. Severity ratings help teams prioritize which problems to fix first.

- **Solution space**: The territory of possible designs, features, and implementations that could address the problem. Jumping to the solution space before the problem space is well understood is one of the most consistent sources of waste in product development.

- **Stakeholder**: Anyone with influence over or a stake in what gets built — product managers, executives, customers, legal, engineering leads. Stakeholders often hold constraints, risks, and institutional knowledge that UX work needs to account for, and they need to be involved at the right moments to avoid late-stage surprises.

- **Support matrix**: A document or reference that maps which user environments, devices, browsers, or assistive technologies a product commits to supporting. Support matrix decisions directly constrain accessibility and design choices; something that works perfectly on a modern desktop may be unusable on older hardware or screen readers.

- **Sunk cost**: Resources already spent that cannot be recovered. Sunk cost bias causes teams to continue building or shipping a feature because of what they have already invested, even when new evidence says it will not serve users. A UX discipline that runs cheap tests early reduces the emotional pull of sunk cost by keeping investment low before validation.

- **Synthesis**: The process of moving from raw research observations to patterns, insights, and actionable conclusions. Synthesis is an active interpretive act — affinity mapping, clustering, coding — not just reading notes; it produces the findings and models (personas, JTBD, journey maps) that constrain downstream design decisions.

- **System model**: How a product actually works under the hood — its data structures, state machines, and implementation logic. The system model often diverges significantly from users' mental models, and when the interface exposes the system model rather than aligning with the mental model, confusion follows.

- **Task**: The specific steps a user takes to pursue a goal within a system. Tasks are concrete and observable ("select a date from the calendar, enter a guest count, click Reserve") while the goal behind them is often abstract. One goal can be achieved through many different task sequences.

- **Task scenario**: A brief, realistic description given to a participant in a usability test that sets up context and gives them something meaningful to accomplish — without telling them how to do it. Good task scenarios describe a realistic situation and desired outcome; bad ones name the interface elements the participant should click, which defeats the purpose.

- **Taxonomy**: The hierarchical classification system used to organize content or features in an information architecture. Taxonomies define categories, subcategories, and membership rules; a taxonomy that reflects how the organization thinks, rather than how users categorize the world, produces findability failures.

- **Think-aloud protocol**: A method used in usability testing where participants narrate their thoughts, decisions, and reactions in real time as they attempt a task. Think-aloud data is rich and qualitative; it reveals not just where users get stuck but why, because you hear their reasoning and misconceptions directly.

- **Touchpoint**: Any moment of contact between a user and a product, service, or organization — a screen, an email, a support call, a notification. Journey maps catalog touchpoints to show the full texture of an experience, including the moments between active product use.

- **Tree testing**: A method for evaluating information architecture by giving participants a text-only representation of a navigation hierarchy and asking them to find specific items. Because there are no visual cues or design to react to, tree testing isolates whether the structure and labels alone are sufficient for findability.

- **Unmoderated testing**: A usability test that participants complete on their own, without a facilitator present, typically using a remote testing platform that records their screen and audio. Unmoderated testing is faster and cheaper to run at scale than moderated testing but loses the ability to probe and follow unexpected threads.

- **User control and freedom**: Nielsen heuristic #3. Users often trigger actions by mistake and need a clearly marked "emergency exit" — an undo, a back button, a cancel option — that lets them leave an unwanted state without punishment. Lack of exit paths creates anxiety and loss of trust.

- **User error (reframed as interface failure)**: The UX-literate perspective that when a user makes a mistake, the correct first question is "what did the interface fail to communicate or prevent?" rather than "why didn't the user read the instructions?" This reframe is not about removing user agency; it is about accepting that when many users make the same mistake, the pattern is information about the design.

- **User experience (UX)**: The totality of how a person feels and functions when interacting with a product across time — before, during, and after use. UX encompasses utility (does it do the right things?), usability (can people use it?), and aesthetics (does it feel good?), and is shaped by context, expectations, and the user's entire journey, not just individual screens.

- **User flow**: A step-by-step diagram of the exact path a user takes through an interface to complete a specific task, including all decision points, branches, error states, and alternative routes. User flows are more granular and system-focused than journey maps; they reveal forgotten edge cases and missing states in a design.

- **User interview**: A structured or semi-structured conversation with a representative user aimed at understanding their goals, behaviors, mental models, and frustrations. User interviews generate qualitative insight, not statistical proof; their value is in surfacing the "why" behind behavior so that design decisions address real needs.

- **User research**: The set of methods — interviews, usability tests, surveys, analytics, field observation — used to understand who users are, what they need, and how they behave. User research is not a phase; it is an ongoing practice that should inform decisions at every stage from discovery through post-launch.

- **Usability**: The degree to which a specific user can use a product to achieve a specific goal effectively, efficiently, and with satisfaction in a specific context of use. Usability is task-relative and user-relative; a product can be highly usable for one user group in one context and completely unusable for another.

- **Usability test**: A research method where representative users attempt realistic tasks on a product while a researcher observes what happens. The goal is to identify where users struggle, not to prove the design works; every session should be treated as an opportunity to discover failures before shipping them.

- **Utility**: Whether a product offers the features and capabilities that users actually need to accomplish their goals. A product can be highly usable and beautiful while having zero utility if it solves a problem users do not have or omits the features required for the job they need to do.

- **Visibility of system status**: Nielsen heuristic #1. The system should always keep users informed about what is happening through appropriate feedback within a reasonable time. Loading indicators, progress bars, success confirmations, and error messages all serve this heuristic; silence after an action is one of the most reliable ways to generate user anxiety.

- **Wireframe**: A low-to-medium fidelity structural sketch of an interface that shows layout, hierarchy, and content placement without committing to visual design. Wireframes are fast to produce, easy to iterate on, and ideal for answering structural and flow questions before investing in visual polish.

- **Wizard-of-Oz prototype**: A testing technique where a human operator manually simulates the behavior of a system that does not yet exist — responding to user inputs behind the scenes — so that participants experience what feels like a working product. It is especially useful for testing AI, conversational, or complex backend-dependent features at near-zero build cost.

- **Workaround**: A behavior users develop to accomplish a goal despite an interface that does not directly support it. Workarounds are one of the most valuable signals in user research — they reveal unmet needs, gaps in current functionality, and the lengths to which users will go to accomplish something important to them.
