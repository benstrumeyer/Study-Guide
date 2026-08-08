# L06 — Talking Without Touching: Observers, Signals, and Event Buses

> **Coupling is the silent tax on every feature you add**: the more your objects know each other's names, the more every change ripples outward — events let you collect that tax once and spend it wisely.

**Tier:** Intermediate  ·  **Lesson handle:** Wire a 'player took damage' event so that a health bar, a sound effect, and an achievement tracker all react without the combat code holding a reference to any of them — then show the same flow using an engine's native signal/event mechanism.

---

## Intuition

Picture a radio station.

The DJ in the booth has no idea who is listening. She doesn't have a list of addresses for every car radio, kitchen speaker, and smartphone tuned to her frequency. She just speaks into the microphone. If you happen to be tuned in, you hear it. If you change the station, she never notices. If ten thousand new listeners tune in, she doesn't have to do anything different. The broadcast and the reception are completely decoupled.

Now picture the opposite. Imagine instead that the DJ had to walk up to every listener personally and tap them on the shoulder. She would need a list of names. She would need to know where everyone was standing. If someone left the room, she would have to update her list or she would eventually knock on a door that no longer exists. Adding a new listener means telling the DJ, personally, that they exist. This is how tightly-coupled code works — and it is exactly as exhausting as it sounds.

Events and messaging are the radio station approach applied to software. One piece of code announces that something happened. It does not know, and does not care, who reacts. The listeners — observers — have signed up in advance to receive that kind of broadcast. When the announcement goes out, every subscriber gets the message and handles it in their own way.

In game architecture, this pattern shows up constantly because games are made of systems that need to know about each other without being fused together. The combat system knows a player took damage. The health bar needs to redraw. The sound engine needs to play a grunt. An achievement system needs to check whether the player is on the last hit point. None of those three systems have anything to do with combat logic — they should not need to be imported into the combat module, they should not need a reference held in a variable, and they should not have to poll every frame just to catch a moment when something changed.

Events make this clean.

---

## What's Actually Happening

### Tight Coupling: The Problem in Concrete Terms

Let's look at what tight coupling looks like in practice. Suppose your combat manager directly calls the health bar when the player takes damage:

```
// pseudocode — tightly coupled
class CombatManager:
    health_bar: HealthBar       // holds a direct reference
    sound_engine: SoundEngine   // holds a direct reference
    achievement_tracker: AchievementTracker  // holds a direct reference

    function apply_damage(amount):
        player.health -= amount
        health_bar.update(player.health)          // direct call
        sound_engine.play("player_hurt")          // direct call
        achievement_tracker.check_low_health()    // direct call
```

This works, but the problems compound over time:

1. **Who-owns-the-reference.** CombatManager must have valid pointers to all three systems at all times. If HealthBar is destroyed (say, during a scene transition), and CombatManager still calls it, you get a crash or a dangling reference error. Now you need lifecycle management just to hold the references.

2. **Addition cost is linear.** Want a screen-shake system? Edit CombatManager. Want a damage-number popup? Edit CombatManager. Every new feature that cares about damage means adding a line to a file that has nothing to do with that feature.

3. **Testing is painful.** To unit-test the damage calculation, you now need to construct — or mock — a HealthBar, a SoundEngine, and an AchievementTracker, even though the test has nothing to do with any of them.

4. **Order of initialization matters.** CombatManager must be created after all three dependencies, or it holds null references. In a complex scene, this becomes a puzzle you solve repeatedly.

### The Observer Pattern: Publish and Subscribe

The observer pattern is the foundational solution. It has two roles:

- **Subject (publisher, emitter):** The thing that announces events. It maintains a list of observers and notifies them all when something happens.
- **Observer (subscriber, listener):** The thing that reacts. It registers itself with the subject and implements a handler function.

The critical move is that the subject's list contains *callbacks or interfaces*, not concrete class references. The subject does not need to know the concrete type of its observers, just that they implement the expected interface (or provide a matching function signature).

In its simplest form:

```
// pseudocode — observer pattern
class CombatManager:
    listeners: List<Callable>   // just a list of functions

    function subscribe(callback):
        listeners.append(callback)

    function apply_damage(amount):
        player.health -= amount
        for callback in listeners:
            callback(player.health, amount)  // notify everyone
```

```
// elsewhere, during setup
combat_manager.subscribe(health_bar.on_player_damaged)
combat_manager.subscribe(sound_engine.on_player_damaged)
combat_manager.subscribe(achievement_tracker.on_player_damaged)
```

Now CombatManager holds no references to HealthBar, SoundEngine, or AchievementTracker. It holds references to *functions* — and in most languages, function references are first-class, lightweight, and easy to manage. When a listener is destroyed, it can unsubscribe itself. When a new feature needs to react, it subscribes without touching CombatManager at all.

### C# Events: The Language-Level Version

C# bakes this pattern into the language itself with the `event` keyword and delegates. Unity code uses this constantly.

```csharp
// C# — using events and delegates

// Define a delegate type for the event signature
public delegate void PlayerDamagedHandler(int currentHealth, int damageTaken);

public class CombatManager : MonoBehaviour
{
    // Declare the event
    public static event PlayerDamagedHandler OnPlayerDamaged;

    public void ApplyDamage(int amount)
    {
        player.Health -= amount;

        // Fire the event — null check required if no listeners are subscribed
        OnPlayerDamaged?.Invoke(player.Health, amount);
    }
}
```

```csharp
// Health bar subscribes
public class HealthBar : MonoBehaviour
{
    private void OnEnable()
    {
        CombatManager.OnPlayerDamaged += HandleDamage;
    }

    private void OnDisable()
    {
        CombatManager.OnPlayerDamaged -= HandleDamage;
    }

    private void HandleDamage(int currentHealth, int damageTaken)
    {
        UpdateDisplay(currentHealth);
    }
}
```

The `+=` and `-=` syntax is syntactic sugar for subscribe and unsubscribe. `OnDisable` is the right place to unsubscribe in Unity — it runs when the object is disabled or destroyed, preventing the "listener that outlives its object" crash.

Unity also offers `UnityEvent`, a serializable version you can wire up in the Inspector without code. UnityEvents are convenient for designers but carry a small overhead compared to raw C# events and are harder to debug when the chain gets long. Raw C# events are generally preferred in code-heavy architectures.

### Signals in Godot

Godot has a first-class version of this concept called **signals**. They are declared on a node, emitted by that node, and connected to handler methods on other nodes — either in code or in the editor's node inspector.

```gdscript
# GDScript — signals in Godot 4

class_name CombatManager
extends Node

signal player_damaged(current_health: int, damage_taken: int)

func apply_damage(amount: int) -> void:
    player.health -= amount
    player_damaged.emit(player.health, amount)
```

```gdscript
# Health bar subscribes in its _ready()
func _ready() -> void:
    var combat = get_node("/root/GameScene/CombatManager")
    combat.player_damaged.connect(_on_player_damaged)

func _on_player_damaged(current_health: int, damage_taken: int) -> void:
    update_display(current_health)
```

In Godot 4, signals are typed: the argument types are declared in the signal definition, and the editor will warn you if you connect a handler with mismatched arguments. This catches an entire category of bugs at edit time rather than runtime. You can also connect signals in the editor's node panel without writing any subscription code, which is useful for one-off UI wiring.

One important Godot concept: signals are, by default, **immediate** — calling `emit()` synchronously calls all connected handlers before `emit()` returns. Godot also supports `connect()` with the `CONNECT_DEFERRED` flag, which queues the call to happen at the end of the current frame's physics or process step. More on that distinction below.

### The Event Bus: Decoupling from the Source

The observer pattern as described still has one coupling: the subscriber needs a reference to the subject to call `subscribe()` on it. If HealthBar needs to find CombatManager in order to subscribe to it, you have replaced one dependency with another.

An **event bus** (also called a message bus or global event system) breaks this remaining link. Instead of subscribing to a specific object, all participants subscribe to a single shared channel — usually a global singleton or a static class. Publishers post events to the bus; subscribers listen to the bus. Neither knows anything about the other.

```
// pseudocode — event bus
class EventBus:
    registry: Map<EventType, List<Callable>>

    static function subscribe(event_type, callback):
        registry[event_type].append(callback)

    static function unsubscribe(event_type, callback):
        registry[event_type].remove(callback)

    static function publish(event_type, data):
        for callback in registry[event_type]:
            callback(data)
```

```
// publisher — no knowledge of subscribers
EventBus.publish(EventType.PLAYER_DAMAGED, { health: 40, damage: 10 })

// subscriber — no knowledge of publisher
EventBus.subscribe(EventType.PLAYER_DAMAGED, health_bar.on_damage)
```

This is the most decoupled form of event handling. The tradeoff is discoverability: when you see `EventBus.publish(PLAYER_DAMAGED, ...)` in the code, it is not immediately obvious who will handle it. You must search the codebase for subscriptions. This makes event buses powerful and slightly opaque — a point we will return to in Pitfalls.

```mermaid
sequenceDiagram
    participant Combat as CombatManager
    participant Bus as EventBus
    participant Health as HealthBar
    participant Sound as SoundManager
    participant Achieve as AchievementTracker
    Combat->>Bus: publish player_damaged, health 40, damage 10
    Bus->>Health: on_player_damaged
    Bus->>Sound: on_player_damaged
    Bus->>Achieve: on_player_damaged
```
*One publish call, three independent reactions — CombatManager never holds a reference to Health, Sound, or Achieve.*

### Immediate vs. Deferred Events

One detail that bites developers: are events processed *immediately* when published, or *queued* and processed at a defined point?

**Immediate (synchronous) events** call all handlers before the publish call returns. They are simple, have no latency, and are easy to reason about when you are debugging — you can step through them in a debugger. The risk is that a handler can modify state mid-frame and create subtle ordering problems. If handler A fires and changes game state, handler B (which fires next for the same event) may see different state than expected.

**Deferred (queued) events** push the event onto a queue and process it at a known, safe point — usually the start of the next frame, or after physics, or during a dedicated "process events" step. This guarantees that event handlers run when the game state is stable. The cost is added latency: a one-frame delay between the event being published and the handlers running. For UI updates this is usually fine; for time-sensitive gameplay reactions it may matter.

Many real systems use a mix: gameplay events (damage applied, enemy died) are immediate because the game logic expects synchronous results; UI events (update health bar, show screen flash) are deferred because they do not need to affect gameplay and stability is more important.

### Decoupling UI from Gameplay: A Killer Application

The place where events earn their reputation most clearly is in separating UI from gameplay logic. UI is fragile. It changes frequently, depends on art assets, may be rebuilt entirely between versions, and runs on a different lifecycle than gameplay objects. UI code does not belong in combat managers or movement controllers.

Events provide a clean seam. The gameplay layer publishes facts: "player health changed", "player entered a new zone", "quest completed". The UI layer subscribes to those facts and renders them. The two layers never directly reference each other. You can replace the entire HUD without touching a single line of gameplay code, and the gameplay code will keep publishing facts to no one until the new UI subscribes.

This pattern is the foundation of architectures like MVC (Model-View-Controller) and its game-specific variants. The game state is the model, the UI is the view, and events are the channel through which the model announces changes without caring about how the view displays them.

---

## The Workflow (copy this)

Use this checklist whenever you need to decouple two systems with events.

1. **Identify the moment.** Find the exact line of code where something happens that other systems need to know about. Name the event clearly: not "combat thing" but "player took damage" — a specific, observable fact about game state, stated in past tense.

2. **Define the event's data payload.** What does a listener need to know? Usually: the new state (current health after damage) and the delta (how much damage was dealt). Keep it minimal — only what listeners will genuinely use.

3. **Choose your mechanism.** Are you in Godot? Use a signal on the emitting node or an autoloaded event bus. In Unity? Use a C# event or UnityEvent. Rolling your own? Write a minimal event bus.

4. **Remove the direct references.** Delete every direct field or property in the publisher that points to a specific listener type. If CombatManager has a `health_bar: HealthBar` field whose only purpose is to call `health_bar.update()`, delete it and replace the call with `event.emit()`.

5. **Wire up subscribers.** In each listener's setup method (`_ready()` in Godot, `OnEnable()` in Unity, an `Initialize()` call elsewhere), subscribe the handler function. Use the correct unsubscribe location (usually `OnDisable` / `_exit_tree`) to avoid memory leaks.

6. **Verify the unsubscribe paths.** For every subscribe, ask: "If this object is destroyed while still subscribed, what happens?" Make sure unsubscription runs before or during destruction.

7. **Test the isolation.** Remove one listener from the scene entirely and confirm the publisher continues working without errors. Add a new dummy listener that logs the event and confirm it receives the call. Neither of these should require touching publisher code.

8. **Document the contract.** Leave a comment near the event definition specifying what the arguments mean and what invariants hold when the event fires (e.g., "health is already reduced when this fires").

---

## Produce the Artifact

Here is the full self-check for this lesson. Work through it step by step and you have met the lesson handle.

### Part 1: Build the manual observer system

Create a minimal project (a new scene or a small standalone script). You need four objects: a `CombatManager`, a `HealthBar`, a `SoundManager`, and an `AchievementTracker`.

**Step 1 — Define the event signature.** Decide what data fires with the event. Use: `current_health: int` and `damage_taken: int`. In a typed language, define a delegate type or signal signature. In a looser language, document the expected argument shape in a comment.

**Step 2 — Publisher with zero references.** Write `CombatManager` so it has no fields of type `HealthBar`, `SoundManager`, or `AchievementTracker`. It holds only a list of callbacks (or a language-level event).

```gdscript
# Godot 4 version
class_name CombatManager
extends Node

signal player_damaged(current_health: int, damage_taken: int)

var _player_health: int = 100

func take_damage(amount: int) -> void:
    _player_health = max(0, _player_health - amount)
    player_damaged.emit(_player_health, amount)
```

**Step 3 — Three independent listeners.** Each listener subscribes in its own `_ready()` and does something meaningfully different:

```gdscript
# HealthBar.gd
func _ready():
    $"/root/Scene/CombatManager".player_damaged.connect(_on_damaged)

func _on_damaged(current_health: int, damage_taken: int) -> void:
    $Bar.value = current_health
    print("Health bar updated to %d" % current_health)
```

```gdscript
# SoundManager.gd
func _ready():
    $"/root/Scene/CombatManager".player_damaged.connect(_on_damaged)

func _on_damaged(current_health: int, damage_taken: int) -> void:
    $HurtSound.play()
    print("Playing hurt sound (damage: %d)" % damage_taken)
```

```gdscript
# AchievementTracker.gd
func _ready():
    $"/root/Scene/CombatManager".player_damaged.connect(_on_damaged)

func _on_damaged(current_health: int, damage_taken: int) -> void:
    if current_health <= 10:
        print("Achievement unlocked: On the Brink!")
```

**Step 4 — Test isolation.** Delete `HealthBar` from the scene. Press play. Confirm that `SoundManager` and `AchievementTracker` still work. There should be no errors from `CombatManager` — it never knew `HealthBar` existed.

**Step 5 — Add a fourth listener without touching CombatManager.** Write a `ScreenShake.gd` that subscribes to `player_damaged` and logs "screen shake triggered". Add it to the scene. Confirm it reacts. You should not have edited a single line of `CombatManager.gd`.

### Part 2: Verify using engine-native signals (Godot) or UnityEvents (Unity)

**Godot path:** Connect one of your handlers via the editor instead of code. In the Scene panel, click on CombatManager's node. Open the Node tab on the right panel, find `player_damaged` in the Signals list, double-click it, and connect it to `HealthBar._on_damaged`. Delete the `connect()` line from `HealthBar._ready()`. Press play. Confirm the health bar still updates. This proves the event mechanism is engine-level, not just your script code.

**Unity path:** Replace the C# event with a `UnityEvent<int, int>` (serializable). In the Inspector, wire it to your HealthBar's handler method through the editor. Confirm it still fires. Then add a second handler to the same UnityEvent through the Inspector without touching C#. Observe that both fire.

You have now produced the artifact. You understand the mechanism both as hand-rolled code and as an engine primitive.

---

## Pitfalls

1. **Forgetting to unsubscribe when an object is destroyed.**
   This is the single most common event bug. If `HealthBar` subscribes to `player_damaged` and then gets removed from the scene, the event list still holds a reference to its method. In Godot, the engine's signal system handles this somewhat gracefully with object lifecycle — but in hand-rolled systems or C# events, calling a method on a destroyed object causes a crash or silent corruption.
   *Fix:* Always pair every subscribe with an unsubscribe. In Unity, subscribe in `OnEnable` and unsubscribe in `OnDisable`. In Godot, subscribe in `_ready` and unsubscribe in `_exit_tree`. In custom systems, call unsubscribe in your object's cleanup/destructor.

2. **Subscribing multiple times to the same event.**
   If `_ready()` is called more than once (scene re-entry, re-initialization), or if the subscribe call is in a loop that runs repeatedly, the same handler can be in the list multiple times. It will fire once for each subscription — so the hurt sound plays three times, the achievement fires three times.
   *Fix:* Guard subscriptions with a flag, use a Set instead of a List for the subscriber collection, or ensure subscribe/unsubscribe are symmetric (call unsubscribe before re-subscribing).

3. **Event spaghetti: events firing other events in chains.**
   Handler A responds to `player_damaged` and fires `ui_updated`. Handler B responds to `ui_updated` and fires `animation_triggered`. Handler C responds to `animation_triggered` and tries to apply damage again. Suddenly you have circular chains that are nearly impossible to trace in a debugger.
   *Fix:* Keep handlers simple — they should react, not re-publish. If a handler genuinely needs to publish another event, make the chain explicit in a comment and document the sequence. Deferred events can help break circular chains because they break the synchronous call stack. Prefer architecture where events flow in one direction: gameplay publishes, UI/audio/effects subscribe and never publish back.

4. **Publishing too granularly — an event for everything.**
   Enthusiastic adoption leads to `OnPlayerMoved`, `OnPlayerRotated`, `OnPlayerJumped`, `OnPlayerLanded`, `OnPlayerIdled` — and subscribers that actually only care about position. Polling every frame is bad, but an event system that fires a thousand events per frame can be worse.
   *Fix:* Events should represent meaningful semantic changes in game state, not raw data mutations. "Player entered combat zone" is a meaningful event. "Player x-position changed by 0.01 units" is a polling disguised as an event. If a downstream system needs fine-grained per-frame data, let it poll a property directly — events are not the only tool.

5. **Putting too much logic in event handlers.**
   A handler that does database queries, spawns game objects, modifies global state, and fires its own events is a liability. When something goes wrong, you have no idea where to look.
   *Fix:* Handlers should do one conceptual thing. If a handler needs to do multiple unrelated things, split it into multiple subscribers. The handler should be a bridge — receive the event, call the appropriate method on the owning system, return.

6. **Using an event bus and then losing discoverability.**
   When you search the codebase for who handles `PLAYER_DAMAGED`, you get no results from reading CombatManager — you have to search for all subscriptions to that event type across the entire project. In large codebases, this can be genuinely painful.
   *Fix:* Establish a convention for where subscriptions live and what they look like. Use typed event classes rather than string keys (a typo in a string key is a silent failure). Keep a comment in the event definition that lists the expected subscribers, updated as a code review habit. Some event bus implementations include a debug mode that logs every publish/subscribe cycle — use it during development.

7. **Assuming events are free.**
   Iterating a subscriber list, calling virtual dispatch, boxing value types into event payloads — these have costs. They are usually negligible, but in hot paths (per-physics-tick, per-bullet-fired) with thousands of subscribers, they add up.
   *Fix:* Measure before optimizing. Use events for state transitions and meaningful moments, not for continuous data streams. For continuous data (e.g., a sensor reporting position every frame), prefer a direct poll or a shared data structure.

---

## Terms Used

- **Coupling:** The degree to which two pieces of code depend on each other's internals. Tight coupling means one must know the other's type and interface; loose coupling means they interact only through a narrow, well-defined channel.

- **Observer pattern:** A design pattern where a subject maintains a list of observers and notifies them when state changes. The subject does not know the concrete types of its observers.

- **Publisher / Emitter:** The object that announces that an event has occurred. It fires or emits the event.

- **Subscriber / Listener / Observer:** An object that registers to receive a specific event and provides a handler function that runs when the event fires.

- **Event:** A named, typed announcement that something happened, optionally carrying data about what happened.

- **Signal (Godot):** Godot's built-in, first-class version of the observer pattern. Declared on a node with `signal name(args)`, emitted with `signal_name.emit(args)`, connected with `signal_name.connect(callable)`.

- **C# event / delegate:** The C# language's built-in mechanism for the observer pattern. A delegate defines the function signature; an event is a field that holds a list of delegates matching that signature.

- **UnityEvent:** Unity's serializable event type that can be wired in the Inspector. Useful for designer-facing connections; carries slight overhead compared to raw C# events.

- **Event bus / Message bus:** A global or centrally-accessible object that acts as the single intermediary for all events. Publishers post to it; subscribers register with it. Neither publisher nor subscriber knows the other exists.

- **Immediate event:** An event whose handlers are called synchronously before the emit/publish call returns. Easy to reason about; risks mid-frame state mutation.

- **Deferred event / Queued event:** An event pushed onto a queue and processed at a defined safe point (e.g., end of frame). Adds latency; improves stability.

- **Payload:** The data carried alongside an event. For "player took damage," the payload might be `{ current_health: 40, damage_taken: 10 }`.

- **Unsubscribe / Disconnect:** The act of removing a handler from an event's subscriber list. Critical to perform when a subscribing object is destroyed.

- **Event spaghetti:** The anti-pattern of events firing events firing more events, creating implicit, hard-to-trace execution chains that span the codebase.

- **Who-owns-the-reference problem:** The difficulty of managing direct object references across lifetime boundaries — if the object you hold a reference to is destroyed, your reference becomes invalid.

- **MVC (Model-View-Controller):** An architectural pattern separating data (model), presentation (view), and logic (controller). Events are one mechanism for the model to notify the view of changes without directly coupling to it.

---

## Going Deeper

**Before moving to the next rung, practice these things:**

1. Build a second event in the same project: `enemy_died`. Wire it to a score counter, a spawn system (that removes the dead enemy's entry from an active list), and an audio system. All three should subscribe independently.

2. Write a minimal event bus from scratch — a singleton with a dictionary keyed by event type holding lists of callbacks. Subscribe the same handlers to it instead of using native signals/events. Observe how the behavior is identical but the wiring looks different.

3. Introduce a deliberate bug: subscribe a handler but forget to unsubscribe it before destroying the object. Observe what happens when the event next fires. This is the failure mode you will remember forever.

4. Read your engine's documentation on signals (Godot) or UnityEvents/C# events (Unity) specifically regarding deferred/queued invocation. Know how to opt into deferred processing and when you would want to.

5. Think about one real system in a game you have played or built where events would have cleaned up the architecture. Name the publisher, the event, and at least three subscribers.

**Bridging to L07 — Data First: Cache, Memory, and True ECS**

Everything you have learned about decoupling through events depends on an implicit assumption: when the event fires, the data it refers to is wherever you expect it to be. The health bar handler receives `current_health: 40` and updates a UI element. Simple enough. But what if there are ten thousand enemies, each with health, armor, position, and a dozen other properties? What if every physics tick, every entity needs to check proximity to every other entity? Suddenly the question is not just *who* sends and receives messages — it is *where the data lives in memory* and *how fast the CPU can touch it*. The entity-component model and true ECS (Entity-Component-System) architectures are built around the insight that game performance lives or dies on memory layout. In L07, you will learn how modern ECS systems eliminate the observer overhead entirely for hot-path game state by co-locating data in arrays that the CPU can blaze through in a single cache-friendly sweep — and how events fit into that world as the signaling layer *above* the tight inner loop, not inside it.

The radio station does not narrate every microsecond of data. It broadcasts the moments that matter. By the time you finish L07, you will know exactly which moments those are.
