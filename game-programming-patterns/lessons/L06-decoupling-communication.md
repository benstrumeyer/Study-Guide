# L06 — Observer, Event Queue, and Service Locator: Systems That Don't Know Each Other

> **The hardest wires to cut are the ones you can't see**: three patterns that let game systems talk without being tangled together.

**Tier:** Intermediate  ·  **Lesson handle:** Implement an achievement system that reacts to gameplay (e.g. 'monster killed') purely through Observer, then convert the hot path to an Event Queue so notifications are processed at a controlled time, and expose the audio system through a Service Locator instead of a Singleton — articulating the risk you just took on.

---

## Intuition

Picture a big-city radio station. The DJ speaks into a microphone and broadcasts on 98.7 FM. She has absolutely no idea who is listening. Thousands of people might be tuned in. Or nobody. She doesn't call each listener's phone before each song. She doesn't need to know their names, where they live, or what they plan to do with the music. She just transmits. Whoever cares, listens. Whoever doesn't, ignores it.

That is the Observer pattern in one image.

Now imagine the station also runs a request line. Callers leave messages on an answering machine. The DJ doesn't drop everything mid-song every time the phone rings. Instead, between songs — at a controlled, chosen moment — she plays back the tape and responds to requests. The music never skips. The requests still get handled. That is the Event Queue: a buffer that decouples *when* something happens from *when* you process it.

Finally, imagine the station's production room has a master audio console. Any DJ who walks in can sit down and use it without knowing which model it is, who made it, or what firmware it's running. There's one console, everyone who needs it can find it, but nobody hardcodes "go get Yamaha DM7 serial number 447." That's the Service Locator: a single known address where you can pick up a service, without coupling yourself to the concrete implementation.

Three patterns. Three different kinds of distance they put between systems. Understanding when each kind of distance is the right medicine is what this lesson teaches.

---

## What's Actually Happening

### The Observer Pattern

Robert Nystrom describes Observer as the most widely used pattern in game programming — and one of the most widely abused. The core idea is simple: one object (the **subject**, sometimes called the **publisher**) maintains a list of objects (the **observers**, or **subscribers**) that want to be notified when something changes. The subject knows nothing about what observers do with the notification. Observers know about the subject only enough to register themselves.

Here is the skeleton in pseudocode:

```
class Subject:
    observers: List<Observer>

    def add_observer(o: Observer):
        observers.append(o)

    def remove_observer(o: Observer):
        observers.remove(o)

    def notify(event: Event):
        for o in observers:
            o.on_notify(event)

class Observer:
    def on_notify(event: Event): ...  # override in subclass
```

The subject fires `notify()` and immediately each observer's `on_notify()` runs — synchronously, in sequence, before `notify()` returns. That synchrony is important: it means the notification is instant, but it also means you are temporarily inside several different systems at once, and that creates hazards we will visit in the Pitfalls section.

**Decoupling in space** is what Observer buys you. The subject doesn't import, reference, or even know the type of its observers. You could add a sound system, an achievement system, a tutorial tooltip system, and a crash-reporter all observing the same `monster_killed` event, and the combat system that fires the event doesn't change one line. You're not wiring point to point; you're broadcasting.

This matters enormously in games because game systems multiply. A sword swing might need to: play a sound, spawn particles, update a quest counter, trigger an achievement, deduct HP, push a combo counter, animate the camera, log analytics, and occasionally unlock a cutscene. If the sword-swing code calls all of those systems directly, it becomes a 200-line mess of imports and couplings that shatters every time you add a new system. With Observer, the sword swing just fires `on_hit` and goes about its business.

**Publish-Subscribe** is a close cousin. The difference is that in Observer the subject holds a direct reference to each observer. In a classic pub-sub system there is a message broker in the middle — a bus or channel — and publishers and subscribers are decoupled even from each other's identity entirely. For most in-process game code, the distinction is academic; when people say "event system" in Unity or Godot they usually mean something along the Observer spectrum.

### The Lapsed Listener and Observer Lifetime

Here is the most common Observer bug in games, and it is silent and nasty: an observer registers with a subject, then is destroyed (the GameObject is deleted, the level is unloaded, the enemy dies) — but it was never removed from the subject's list. The subject later calls `on_notify()` on a dangling pointer or a garbage-collected object, and you get a crash or undefined behavior.

This is called the **lapsed listener problem**. The fix is disciplined cleanup: every observer must remove itself before it dies. In C++, do it in the destructor. In a GC language like C# (Unity), do it in `OnDisable` or `OnDestroy`. In Godot GDScript, do it in `_exit_tree`. This isn't optional housekeeping — it is a contract the observer pattern imposes on you.

A secondary lifetime hazard is **observer-while-iterating**: if an observer's `on_notify` callback itself adds or removes observers from the subject's list, you are mutating the list while iterating over it. Instant undefined behavior (or a missed notification, or a crash, depending on your language). The fix is to iterate over a snapshot copy, or queue the add/remove operations and apply them after the loop finishes.

### Synchronous Notification: Ordering and Re-entrancy

Because Observer notifications are synchronous, you inherit two headaches:

**Ordering.** If observers A, B, and C are registered in that order, they are always notified in that order. Usually fine. But if B's `on_notify` has a side effect that A assumed it owned first (say, both read and write a shared health variable), your behavior becomes registration-order-dependent, which is fragile. The pattern gives you no guarantee about order, and you should not rely on it.

**Re-entrancy.** Observer A's `on_notify` triggers another event that fires another round of `notify()` on the same subject, which calls all observers again, including A, which triggers another event... stack overflow, or worse, a logic loop that corrupts state before you even see the bug. Re-entrant event systems require explicit guards: a flag that says "currently notifying, defer this" or a queue that buffers incoming events while dispatch is in progress.

This is exactly the pressure that pushes you toward the Event Queue.

### The Event Queue Pattern

The Event Queue is the Observer pattern's calmer, more controlled sibling. Instead of notifying observers synchronously the instant an event occurs, the subject (or any sender) **enqueues** the event into a buffer. At a later, controlled point in the game loop — typically at the start or end of a frame, or in a dedicated "flush" step — your game drains the queue and dispatches each event to its handlers.

```
class EventQueue:
    queue: RingBuffer<Event>

    def enqueue(event: Event):
        queue.push(event)

    def process_all():
        while not queue.empty():
            event = queue.pop()
            dispatch(event)  # call registered handlers for event.type
```

**Decoupling in time** is the new gift here. The code that fires `monster_killed` no longer needs to think about when the achievement system, sound system, and analytics system are ready to receive. It just drops the event in the queue and moves on. Processing happens when the game chooses — once per frame, or in a background thread, or during a loading screen.

```mermaid
sequenceDiagram
    participant Combat as CombatSystem
    participant Queue as EventQueue
    participant Achieve as AchievementSystem

    Note over Combat,Achieve: Plain Observer - synchronous, immediate
    Combat->>Achieve: notify MONSTER_KILLED
    Achieve-->>Combat: on_notify runs before notify returns

    Note over Combat,Queue: Event Queue - buffered, decoupled in time
    Combat->>Queue: enqueue MONSTER_KILLED
    Queue-->>Combat: returns immediately, no dispatch yet
    Queue->>Achieve: flush dispatches on_notify next frame
```

*Observer notifies mid-frame and blocks until every listener returns; Event Queue lets the sender move on and defers dispatch to a controlled flush point.*

This has concrete gameplay benefits:

- **No mid-frame surprises.** If achievements and sound effects process at the start of each frame, you always know exactly when they run relative to physics, AI, and rendering. No re-entrancy hazards from nested notifications.
- **Batch processing.** If the same event fires 40 times in one frame (40 monsters die in an explosion), you can coalesce duplicates and play one "combo" sound effect instead of 40 stacked sounds that blow the audio system.
- **Thread safety is tractable.** A lock-free ring buffer lets one thread enqueue and another thread dequeue without contention, which is how modern engines move audio and physics off the main thread.

**The cost** is latency. An event fired this frame is processed next frame (or whenever the queue drains). For most game events that's fine — a 16ms delay before an achievement popup is imperceptible. For events that require immediate same-frame response (damage calculation, collision resolution), synchronous Observer is still correct.

Nystrom's treatment of Event Queue in "Game Programming Patterns" is particularly valuable on the ring buffer implementation: a fixed-size circular buffer means no heap allocation per event, which is important on hot paths in a game that targets 60fps. Events are usually small structs (an enum type plus a union of payload data) that fit comfortably in a cache line.

### The Service Locator Pattern

The Observer and Event Queue patterns solve "who listens and when." The Service Locator solves a different problem: "how does code that needs an audio system, a renderer, or a logging service get access to it, without hardcoding a global or a singleton?"

The naive solution is a global variable:

```
// somewhere at global scope
AudioSystem* gAudio = new AudioSystem();

// deep inside game code
gAudio->play("explosion.wav");
```

That works until you want to swap in a null audio system during automated tests, or a mocked one during loading, or a networked one for a remote player. You can't, because every caller has a hardcoded reference to the concrete type.

The Singleton pattern (one instance, globally accessible) solves the multiple-instances problem but makes the global-dependency problem worse — it bakes the concrete type into the access mechanism. Nystrom is famously cautious about Singleton; his chapter on it is mostly a warning. The problem is not that there is one instance; the problem is that every caller is tightly coupled to *how* they reach that instance.

The Service Locator separates the *interface* from the *location* of the implementation:

```
class Locator:
    _audio: AudioService = NullAudio()  # starts with a safe default

    @staticmethod
    def get_audio() -> AudioService:
        return Locator._audio

    @staticmethod
    def provide(service: AudioService):
        Locator._audio = service if service is not None else NullAudio()
```

The `AudioService` is an abstract interface (or base class). The `NullAudio` is a no-op implementation that satisfies the interface and does nothing — this is the **Null Object pattern** applied as a default. During the game, you call `Locator.provide(RealAudioSystem())`. During tests, you call `Locator.provide(MockAudio())`. During a cutscene where you want silence, you call `Locator.provide(NullAudio())`.

Code that needs audio just calls `Locator.get_audio().play("boom.wav")`. It never knows whether the thing behind the interface is real, mocked, null, or something you haven't invented yet.

**What you just took on.** This is the honest part. Service Locator is global state with a polite mask on. The dependency is no longer explicit in a constructor or function signature — it's hidden. If you call `Locator.get_audio()` from inside three nested systems, each of those systems has a hidden dependency on the audio service being registered. You cannot look at a system's constructor and know what it needs. This makes:

- **Testing harder** if you forget to register the service before running a test.
- **Order-of-initialization bugs** possible: if AudioSystem registers itself in its constructor, and something calls `get_audio()` before that constructor runs, you silently get NullAudio.
- **Dependency graphs invisible**: tools that analyze dependencies (linkers, test isolation frameworks, hot-reload systems) cannot see through the locator.

Prefer explicit dependency injection (passing services as constructor parameters) for systems you control and that have few callers. Use Service Locator for genuinely cross-cutting global services — audio, logging, analytics — where threading dependency injection through every layer of your call stack would cost more than it saves. Know which case you're in before you reach for the locator.

### How These Three Patterns Relate

Think of them as three answers to the question "who needs to know what, and when":

| Pattern | Decoupling achieved | Cost |
|---|---|---|
| Observer | Sender doesn't know receivers | Synchronous; re-entrancy risk |
| Event Queue | Sender doesn't know receivers or *when* | Latency; queue management |
| Service Locator | Caller doesn't know concrete implementation | Hidden dependencies; init order |

In a real game you use all three. The combat system fires events through an Event Queue. The achievement system and audio system subscribe to those events via Observer callbacks. The audio system itself is retrieved through a Service Locator so that tests and cutscenes can swap it out. The patterns compose.

---

## The Workflow (copy this)

Use this sequence any time you design a new system that will communicate across boundaries:

1. **Identify the boundary.** Where does one system end and another begin? (Combat vs. Audio, Physics vs. UI, Player vs. Achievement.) Each boundary is a candidate for decoupling.

2. **Ask: does the sender need to know the receiver?** If yes, direct call. If no, Observer or pub-sub.

3. **Ask: does the sender care about immediate response?** If yes (damage calc, collision), synchronous Observer. If no (sound, achievement, analytics), Event Queue.

4. **Define the event type.** An event is a small value: a type enum plus the minimum payload the receiver needs. Do not pass the entire game state.

5. **Implement Subject with add/remove.** Keep it simple. A `std::vector` or `List` of observers is fine for most games; a sorted priority list only if ordering genuinely matters.

6. **Implement Observer with a clear contract.** Every observer is responsible for removing itself before it is destroyed. Document this. Enforce it in your base class or interface.

7. **For hot paths, switch to Event Queue.** Replace `notify()` with `enqueue()`. Add a `flush()` call in your game loop at the right moment. Start with a simple `std::queue` or `List`; upgrade to a ring buffer when you have profiler evidence that allocation matters.

8. **For global services, build a Service Locator with a Null default.** Never let `get_audio()` return `null`. Use the Null Object pattern as the default so callers never have to null-check.

9. **Document what you just hid.** Leave a comment on every `provide()` call and every `get_audio()` call explaining the dependency chain. This is the discipline that makes Service Locator safe.

10. **Test with the Null implementation first.** Run your tests without registering any real service. If they pass, your system has no hidden assumptions about the service's behavior. Then register a mock and test the interactions.

---

## Produce the Artifact

Here is a step-by-step walkthrough for building the lesson handle from scratch. Implement in whatever language you're comfortable with; pseudocode is shown here.

### Step 1: Define your event

```
enum GameEventType:
    MONSTER_KILLED
    PLAYER_DAMAGED
    LEVEL_COMPLETED

struct GameEvent:
    type: GameEventType
    payload: dict  # e.g. {"monster_id": 42, "monster_type": "goblin"}
```

Keep it small. The payload is whatever the receiver genuinely needs to respond — not the entire game world.

### Step 2: Build the Subject (the combat system)

```
class Observer:
    def on_notify(event: GameEvent): ...  # abstract

class CombatSubject:
    _observers: List<Observer> = []

    def add_observer(o: Observer):
        _observers.append(o)

    def remove_observer(o: Observer):
        _observers.remove(o)

    def notify(event: GameEvent):
        snapshot = list(_observers)  # iterate over copy — re-entrancy guard
        for o in snapshot:
            o.on_notify(event)
```

Notice the snapshot copy. This is your re-entrancy guard for the case where an observer's callback modifies the observer list.

### Step 3: Implement the AchievementSystem as an Observer

```
class AchievementSystem(Observer):
    _monsters_killed: int = 0

    def on_notify(event: GameEvent):
        if event.type == MONSTER_KILLED:
            _monsters_killed += 1
            if _monsters_killed == 10:
                unlock_achievement("Slayer")
            if _monsters_killed == 100:
                unlock_achievement("Exterminator")

    def unlock_achievement(name: str):
        print(f"Achievement unlocked: {name}")
        # In a real game: save to profile, show UI popup, play sound
```

The combat system has no reference to `AchievementSystem`. It doesn't import it, doesn't know it exists. The achievement system registers itself, and from that point on, every kill is automatically tracked.

### Step 4: Wire it up

```
combat = CombatSubject()
achievements = AchievementSystem()
combat.add_observer(achievements)

# Somewhere in combat resolution:
combat.notify(GameEvent(MONSTER_KILLED, {"monster_type": "goblin"}))
```

At this point you have a pure Observer achievement system. Test it. Kill ten monsters. Confirm the achievement fires.

### Step 5: Convert the hot path to an Event Queue

Imagine your game has a spell that kills 50 goblins in one frame. Fifty synchronous `on_notify` calls, potentially stacking sound effects, UI popups, and analytics pings all mid-physics-update. Let's buffer that.

```
class EventQueue:
    _queue: List<GameEvent> = []

    def enqueue(event: GameEvent):
        _queue.append(event)  # swap for ring buffer when profiler says so

    def flush():
        # drain the queue — process everything enqueued this frame
        events_this_frame = list(_queue)
        _queue.clear()
        for event in events_this_frame:
            _dispatch(event)

    def _dispatch(event: GameEvent):
        for observer in _observers:
            observer.on_notify(event)

    def add_observer(o: Observer):
        _observers.append(o)

    _observers: List<Observer> = []
```

In your game loop:

```
def game_loop():
    while running:
        process_input()
        update_physics()
        update_ai()

        # combat fires events into the queue during update_physics/update_ai
        # NOW we process them, safely, after the hot path is done
        event_queue.flush()

        render()
```

The fifty goblin deaths enqueue fifty events. `flush()` processes them all at one controlled moment. You can now coalesce: if your achievement system processes events in batch, it can count all 50 kills and unlock "Mass Murderer" once rather than popping 50 intermediate notifications.

Update `CombatSystem` to enqueue instead of notify:

```
class CombatSystem:
    _event_queue: EventQueue

    def kill_monster(monster):
        monster.die()
        _event_queue.enqueue(GameEvent(MONSTER_KILLED, {"monster_type": monster.type}))
```

The achievement system stays exactly the same — it still implements `Observer.on_notify`. The only change is that it now receives notifications from the queue's dispatch rather than directly from combat.

### Step 6: Build the Service Locator for audio

```
class AudioService:  # abstract interface
    def play(sound_name: str, volume: float = 1.0): ...
    def stop_all(): ...

class NullAudio(AudioService):  # safe default
    def play(sound_name: str, volume: float = 1.0): pass  # do nothing
    def stop_all(): pass

class RealAudioSystem(AudioService):
    def play(sound_name: str, volume: float = 1.0):
        # load sound, submit to audio thread, etc.
        print(f"Playing {sound_name} at volume {volume}")
    def stop_all():
        # halt all active voices

class Locator:
    _audio: AudioService = NullAudio()

    @staticmethod
    def get_audio() -> AudioService:
        return Locator._audio

    @staticmethod
    def provide(service: AudioService):
        if service is None:
            Locator._audio = NullAudio()
        else:
            Locator._audio = service
```

In your game startup:

```
Locator.provide(RealAudioSystem())
```

In your achievement system (now also playing a sound):

```
class AchievementSystem(Observer):
    def unlock_achievement(name: str):
        print(f"Achievement unlocked: {name}")
        Locator.get_audio().play("achievement_fanfare.wav")
```

In your tests:

```
class MockAudio(AudioService):
    sounds_played: List<str> = []
    def play(sound_name, volume=1.0):
        sounds_played.append(sound_name)
    def stop_all(): pass

def test_achievement_plays_sound():
    mock = MockAudio()
    Locator.provide(mock)
    achievements = AchievementSystem()
    for i in range(10):
        achievements.on_notify(GameEvent(MONSTER_KILLED, {}))
    assert "achievement_fanfare.wav" in mock.sounds_played
    Locator.provide(None)  # reset to NullAudio after test
```

### Step 7: Articulate the risk

Write this down in a comment or a decision log entry. Here is what it should say:

> By using a Service Locator for audio, `AchievementSystem` now has a hidden dependency on `Locator.get_audio()`. If this system is instantiated before `Locator.provide()` is called during startup, it will silently use NullAudio and make no sound. This will not crash, but it will be confusing in testing and will swallow bugs in initialization order. Every caller of `Locator.get_audio()` is implicitly dependent on startup having completed. Tests that use `AchievementSystem` must call `Locator.provide(MockAudio())` in their setup, and `Locator.provide(None)` in their teardown to avoid state bleed between tests.

That is the full artifact. You have an Observer achievement system, an Event Queue for controlled dispatch, and a Service Locator for audio — and you know exactly what you traded away.

---

## Pitfalls

1. **Forgetting to remove observers when objects die.**
   Observer A registers with Subject B. A is destroyed (level unload, enemy death). B still holds a reference to A. On the next event, B calls A's `on_notify` through a dangling pointer or a dead object reference. Crash, or silent corruption.
   *Fix:* Make observer removal part of the object's destruction contract — in C++ the destructor, in C# `OnDestroy`, in Godot `_exit_tree`. Consider a weak-reference observer list that automatically prunes dead observers before each notification pass.

2. **Modifying the observer list during notification.**
   Observer A's `on_notify` registers or removes Observer C while the subject is still iterating its list. You either skip C, notify C twice, or crash with an iterator invalidation.
   *Fix:* Iterate over a snapshot copy of the observer list (as shown in the artifact), or maintain a pending-add/pending-remove queue and apply changes after the notification loop ends.

3. **Trusting notification order.**
   Your achievement system assumes it always hears `MONSTER_KILLED` before the UI system, because that's how you registered them. Someone adds a new observer, or you refactor registration order, and the behavior silently changes.
   *Fix:* Design observer callbacks to be order-independent. If two observers genuinely need ordered behavior, model that relationship explicitly (one calls the other directly, or they use separate event types).

4. **Abusing Event Queue for immediate-response events.**
   You queue a collision event because you want to decouple physics from the damage system. The damage system processes it next frame. Physics has already moved on. The player takes damage for a collision that their position no longer matches.
   *Fix:* Reserve Event Queue for communications where a one-frame delay is acceptable (sound, achievements, analytics, UI). Keep collision resolution, damage calculation, and physics corrections synchronous.

5. **Letting the Event Queue grow unboundedly.**
   A pathological game state (giant explosion killing thousands of enemies) fills the queue with thousands of events. Flush takes 100ms. Frame drops.
   *Fix:* Cap the queue size. In your flush, process a maximum of N events per frame and leave the rest for next frame. Or coalesce: instead of N individual `MONSTER_KILLED` events, coalesce to a single `MONSTERS_KILLED {count: N}` event during enqueue when the type is identical.

6. **Service Locator with a null-returning get.**
   `get_audio()` returns `null` if no service has been registered. Every caller must null-check, or risk a null pointer crash.
   *Fix:* Always initialize the locator to a Null Object implementation. The Null Object does nothing but satisfies the interface. Callers never need to null-check, and bugs become "no sound was played" rather than "game crashed."

7. **Leaking service locator state between tests.**
   One test registers a mock audio service. The next test runs without knowing the mock is still in place. It receives mock behavior expecting real behavior, and fails mysteriously.
   *Fix:* Every test that calls `Locator.provide()` must call `Locator.provide(null)` in teardown, or reset to a fresh NullAudio. Use a test fixture or setup/teardown hooks to enforce this.

8. **Using Service Locator as an excuse to avoid dependency injection.**
   `Locator.get_X()` for every service your system needs. Constructor signatures are empty. It looks clean until you try to test anything in isolation — you have to know every hidden dependency and register each one.
   *Fix:* Limit Service Locator to genuinely global, cross-cutting services (audio, logging, telemetry). For everything else, pass dependencies explicitly through constructors. The rule of thumb: if only 3 or more layers of code separate the caller from the provider, a locator might be justified. If you can pass it as a parameter without pain, do that instead.

---

## Terms Used

- **Subject** — the object that holds a list of observers and sends notifications when its state changes; also called "publisher" or "observable."
- **Observer** — an object that registers with a subject and receives callbacks when the subject fires an event; also called "subscriber" or "listener."
- **Publish-Subscribe (pub-sub)** — a messaging pattern where publishers and subscribers are mediated by a broker or bus; observers and subjects never hold direct references to each other.
- **Decoupling in space** — the sender does not know the identity or type of its receivers; Observer achieves this.
- **Decoupling in time** — the sender does not know *when* its message will be processed; Event Queue achieves this.
- **Lapsed listener problem** — a bug where an observer is destroyed but not removed from the subject's list, causing the subject to call into dead memory or a garbage-collected object.
- **Re-entrancy hazard** — a bug where a callback triggered by a notification itself triggers another notification on the same subject before the first dispatch has completed, causing stack overflow, infinite loops, or corrupted iteration.
- **Observer-while-iterating** — the specific re-entrancy hazard of modifying the observer list while the notification loop is in progress.
- **Event Queue** — a buffer that stores events as they are fired and dispatches them at a controlled later point; achieves decoupling in time.
- **Ring buffer** — a fixed-size circular array used to implement a queue without heap allocation per element; common for Event Queue implementations on hot paths.
- **Event coalescing** — merging multiple identical events in the queue into one before dispatch; prevents redundant processing when the same event fires many times in one frame.
- **Service Locator** — a pattern that provides a single access point for retrieving service instances without coupling callers to concrete implementations.
- **Null Object pattern** — an implementation of an interface that does nothing (safely) and is used as a default to avoid null-pointer conditions.
- **Hidden dependency** — a dependency that is not visible in a function or constructor signature, typically retrieved through a global or service locator; makes systems harder to test and audit.
- **Singleton** — a pattern guaranteeing a class has only one instance and providing global access to it; similar to Service Locator but couples callers to the concrete type and provides no swap mechanism.
- **Dependency injection** — the practice of passing dependencies to a class through its constructor or methods rather than having the class retrieve them globally; the explicit alternative to Service Locator.

---

## Going Deeper

**Practice before the next rung:**

- Extend the artifact's Event Queue to coalesce duplicate event types: if `MONSTER_KILLED` is fired 10 times before flush, produce one event with a `count: 10` payload. Verify your achievement system still unlocks correctly.
- Add a second service to your Service Locator — a logging service — and write a test that verifies a `MockLogger` receives the expected log entries when an achievement unlocks.
- Introduce a bug intentionally: register an observer, then destroy it without removing it, and observe the crash. Then fix it with the weak-reference or explicit-removal approach and confirm the fix.
- Read Nystrom's Observer, Event Queue, and Service Locator chapters in "Game Programming Patterns" (available free at gameprogrammingpatterns.com). Pay particular attention to his warning in the Service Locator chapter: he calls it "a bit of a sneaky singleton" and is blunt about the tradeoffs.

**To deepen further:** Study how Godot's signal system implements Observer at the engine level (signals are typed, named, and connections are managed automatically during node lifecycle), and how Unity's `UnityEvent` and C# `event` keyword compare. Look at how game engines like Unity handle message passing between scenes (where the Service Locator pattern often underpins systems like `FindObjectOfType` — which is, deliberately, a locator with very bad performance characteristics).

**Bridging to Rung 7 — Data-Driven Content:** Every event in your queue has a type. Right now that type is a hardcoded enum. What if the type were a string loaded from a data file? What if the observers themselves were configured in a table — "this file says: when MONSTER_KILLED, trigger achievement ID 7 if kill_count > 10"? You'd be halfway to a data-driven event system where designers can wire up game logic without touching code. That's the next step: moving your game's content — not just assets, but behaviors, rules, and configurations — out of code and into data that lives in files, tables, or scriptable objects. Rung 7 explores exactly how that shift is made, why it's one of the most powerful scalability moves in professional game development, and what you give up when your logic is no longer in the compiler's hands.
