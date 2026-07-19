# Events (`Sia/Events`)

This module owns Sia's event infrastructure: a generic publish/subscribe engine (`Dispatcher<TTarget,TKey,TEvent>`), buffered delivery (`EventQueue`, `EventChannel`), higher-order control-event vocabulary (cancel/pause/resume/revert), and caller-managed histories. The higher-order types do not implement control semantics by themselves.

In the World → Entity → Host → Component → System pipeline, this module is the wiring between them: `WorldDispatcher` (Worlds module) is a `Dispatcher` specialized for `Entity` targets, `[Sia]`-generated component views send events through it on every `Set`, and `SystemBase` (Systems module) uses `IEventUnion` as a trigger/filter to decide which events cause a system to run. The module exists separately from Worlds/Entities because event delivery — listener registration, ordering, buffering, cancellation — is a self-contained concern with its own invariants (see Design Notes) that has nothing to do with component storage.

## Files

| File | Responsibility |
|---|---|
| `Dispatcher.cs` | Core synchronous pub/sub engine: global, per-event-type, and per-target listener registries. |
| `EventChannel.cs` | Buffered event sender with priority sort and conditional deferral; flushed explicitly via `Relay`. |
| `EventQueue.cs` | Concurrent FIFO enqueue buffer in front of an `IEventSender`; intended for multiple producers and one explicit `Submit` drainer. |
| `EventTypeIndexer.cs` | Static-generic-cache assigning each closed `IEvent` type a process-wide `int` index. |
| `EventUnion.cs` | Arity-generated (`T1`..`T16`) type-list of event types, used as a system trigger/filter. |
| `Extensions/EventQueueExtensions.cs` | `CreateEventQueue` extension for constructing an `EventQueue` from any `IEventSender`. |
| `HigherOrder/HOEvents.cs` | Concrete `Cancel<TEvent>`, `Pause<TEvent>`, `Resume<TEvent>`, `Revert<TEvent>` control events. |
| `HigherOrder/Interfaces/ICancelEvent.cs` | Marker for the "cancel" control event. |
| `HigherOrder/Interfaces/ICancellableEvent.cs` | Marker an ordinary event implements to declare itself cancellable. |
| `HigherOrder/Interfaces/IHigherOrderEvents.cs` | Defines `IHigherOrderEvent`, the common contract (`InnerEventType`) for all control events. |
| `HigherOrder/Interfaces/IPausableEvent.cs` | Marker an ordinary event implements to declare itself pausable. |
| `HigherOrder/Interfaces/IPauseEvent.cs` | Marker for the "pause" control event. |
| `HigherOrder/Interfaces/IResumeEvent.cs` | Marker for the "resume" control event. |
| `HigherOrder/Interfaces/IRevertableEvent.cs` | Marker an ordinary event implements to declare itself revertible. |
| `HigherOrder/Interfaces/IRevertEvent.cs` | Marker for the "revert" control event. |
| `Histories/EventPair.cs` | `(Target, Event)` value tuple stored in a history log. |
| `Histories/InfiniteHistory.cs` | Unbounded `List`-backed `IHistory` implementation. |
| `Histories/Interfaces/IHistory.cs` | Read-only, appendable event log contract. |
| `Histories/SizedHistory.cs` | Fixed-capacity ring-buffer `IHistory` implementation. |
| `Interfaces/IDeferrableEvent.cs` | Contract letting an event ask `EventChannel` to postpone delivery. |
| `Interfaces/IEvent.cs` | Root marker interface for every event type in Sia. |
| `Interfaces/IEventListener.cs` | Generic-method listener contract implemented by dispatcher observers. |
| `Interfaces/IEventSender.cs` | Common `Send<UEvent>` contract shared by `Dispatcher`, `EventChannel`, `EventQueue`. |
| `Interfaces/IEventUnion.cs` | Contract behind the `EventUnion<T1..T16>` family. |
| `Interfaces/ISortableEvent.cs` | Contract giving an event a sort `Priority` inside `EventChannel`. |
| `SingletonEvent.cs` | Base class for stateless, zero-allocation-after-first-use marker events. |

## Key Types

### Core Pub/Sub

#### `IEvent`
Empty marker interface (`public interface IEvent;`). Every event type — component `Set` events, higher-order control events, user events — implements it, directly or transitively. Carries no members; it exists purely so generic constraints (`where TEvent : IEvent`) can bound "anything sendable."

#### `IEventSender<in TTarget, in TEvent>`
```csharp
void Send<UEvent>(TTarget target, in UEvent e) where UEvent : TEvent;
```
The common sending contract. `Dispatcher`, `EventChannel`, and `EventQueue` all implement it, which is what lets them compose — an `EventChannel` can `Relay` into a `Dispatcher`, a `Dispatcher` can be wrapped by an `EventQueue` via `CreateEventQueue`, and so on, all through this one interface.

#### `IEventListener<in TTarget>`
```csharp
bool OnEvent<TEvent>(TTarget target, in TEvent e) where TEvent : IEvent;
```
A generic method, so one listener object can observe any event type. Registering a value-type listener through the interface can box it; use a class when listener identity/unsubscription matters. Returning `true` removes that listener from the registry invoking it during the same dispatch pass.

#### `Dispatcher<TTarget, TKey, TEvent>` / `Dispatcher<TTarget, TEvent>`
Abstract base (`TKey : notnull`, `TEvent : IEvent`) implementing `IEventSender<TTarget, TEvent>`; `Dispatcher<TTarget, TEvent> : Dispatcher<TTarget, TTarget, TEvent>` (`TTarget : notnull`) is the ready-to-use subclass where the target itself is the lookup key (`GetKey` just returns `target`). A custom subclass can override `GetKey` to key by something derived from the target instead (e.g. an id field).

Three independent listener registries, all consulted on every `Send`:
- **Global** — `List<IEventListener<TTarget>>`, fires for every event regardless of type or target.
- **Per-event-type** — `Listener<UEvent>` delegates (`delegate bool Listener<UEvent>(TTarget target, in UEvent e)`), stored in per-closed-type `List<Listener<UEvent>>` instances that live in an `ArrayBuffer<object>` (see `Buffers.md`) indexed by `EventTypeIndexer<UEvent>.Index` — an O(1) slot lookup with no `Dictionary<Type,_>` or reflection.
- **Per-target** — `Dictionary<TKey, List<IEventListener<TTarget>>>`; the per-target `List<>` instances are recycled through a `_targetListenersPool` `Stack<>` so repeated listen/unlisten-all churn on the same key doesn't reallocate.

Members: `Listen(IEventListener<TTarget>)`, `Listen<UEvent>(Listener<UEvent>)`, `Listen(TTarget, IEventListener<TTarget>)` and matching `Unlisten*` overloads, `UnlistenAll<UEvent>()`, `UnlistenAll(TTarget)`, `Clear()`, and `Send<UEvent>(TTarget, in UEvent)`. `Send` runs global listeners, then type listeners, then target listeners. `Unlisten*` and `Clear` check `_sending`; `Listen*` does not. A single Boolean does not correctly model nested `Send` depth.

#### `EventTypeIndexer<T>`
```csharp
public static class EventTypeIndexer<T> where T : IEvent
{
    public static int Index { get; } = EventTypeIndexerShared.GetNext();
}
```
The static-generic-cache idiom applied to events: the CLR allocates one static field per closed generic instantiation, so `EventTypeIndexer<Damaged>.Index` and `EventTypeIndexer<Healed>.Index` are two distinct `int`s assigned once, in first-touch order, via `Interlocked.Increment` on a shared counter (`EventTypeIndexerShared`). This is what lets `Dispatcher` use a growable array (`ArrayBuffer<object>`) instead of a `Dictionary<Type, _>` for per-event-type listener storage. The same trick appears as `TypeIndexer<T>` in Auxiliary and `EntityDescriptor<TEntity>` in Entities.

#### `EventUnion<T1>` … `EventUnion<T1..T16>` / `IEventUnion`
```csharp
public interface IEventUnion
{
    ITypeUnion EventTypes { get; }
    static abstract void HandleEventTypes(IGenericTypeHandler<IEvent> handler);
}

public class EventUnion<T1> : IEventUnion
    where T1 : IEvent, new()
{
    public static ITypeUnion StaticEventTypes { get; } = new TypeUnion<T1>();
    public ITypeUnion EventTypes => StaticEventTypes;
    public static void HandleEventTypes(IGenericTypeHandler<IEvent> handler) => handler.Handle<T1>();
}
```
An arity-generated family (`T1` through `T16`, every `Ti : IEvent, new()`) that wraps `TypeUnion<T1..>` metadata and visits member types through `IGenericTypeHandler<IEvent>` without reflection. Each arity has an `EventUnion.Of<T1..T16>()` factory for type inference. Type-union equality caveats still apply.

#### `SingletonEvent<TEvent>`
```csharp
public abstract class SingletonEvent<TEvent> : IEvent
    where TEvent : new()
{
    public static TEvent Instance { get; } = new();
    protected SingletonEvent()
    {
    }
}
```
Base for stateless marker events: derive as `sealed class Foo : SingletonEvent<Foo> { }` and every caller reuses `Foo.Instance` instead of allocating a new `Foo` per send. `HOEvents.Cancel<TEvent>`, `Pause<TEvent>`, and `Resume<TEvent>` are all built this way.

### Queued & Buffered Delivery

`Dispatcher.Send` is **immediate**: it walks listener lists synchronously before returning. `EventQueue` and `EventChannel` buffer delivery until `Submit()`/`Relay()`. Only `EventQueue` is appropriate for concurrent producers at this commit.

#### `EventQueue<TTarget, TEvent>`
Constructed with a `receiver: IEventSender<TTarget, TEvent>` (or via `receiver.CreateEventQueue()`). `Send<UEvent>` allocates a `Sender<UEvent>` class containing `(target, event)` and enqueues it into `ConcurrentQueue<ISender>`; multiple producers may enqueue concurrently. One consumer should call `Submit()`, which dequeues before forwarding. If the receiver throws, that event is lost and the remaining queue stays pending. Concurrent submitters would invoke the receiver concurrently and do not preserve a single delivery order.

#### `EventQueueExtensions.CreateEventQueue<TTarget, TEvent>`
```csharp
public static EventQueue<TTarget, TEvent> CreateEventQueue<TTarget, TEvent>(
    this IEventSender<TTarget, TEvent> receiver) where TEvent : IEvent
```
Sugar for `new EventQueue<TTarget, TEvent>(receiver)`, callable on a `Dispatcher`, another `EventQueue`, or an `EventChannel` since all three implement `IEventSender`.

#### `EventChannel<TTarget, TEvent>`
Also implements `IEventSender<TTarget, TEvent>`. `Send` doesn't deliver — it appends an entry to whichever of two internal buffers (`_events1`/`_events2`) is currently "active," selected by a `_swapTag` bit. `Relay(IEventSender<TTarget, TEvent> receiver)` does the actual delivery:
- Takes a lock around `Relay` and flips `_swapTag` before draining. `Send` is unsynchronized and appends to ordinary `List<T>` instances; a producer can read the old tag and race the drain, and several producers can race one another.
- If the event implements `ISortableEvent` (`int Priority { get; }`), that priority is captured at `Send` time; on `Relay`, the batch is sorted by `(Priority, insertion index)` — the insertion index is a stable tiebreaker so equal-priority events still fire in `Send` order (plain `List<T>.Sort` is not stable on its own).
- If the event implements `IDeferrableEvent<TTarget>` (`bool ShouldDefer(in TTarget target)`), it is *not* placed in the immediate batch. It's checked at `Relay` time: if `ShouldDefer` is still `true` it's parked in a `LinkedList<DeferredEventEntry>` and re-checked on every subsequent `Relay` call until it returns `false`, at which point it's merged into that `Relay`'s sorted batch. There is no timeout — an event can be deferred forever if its predicate never flips.
- If `receiver`'s handling of one event throws partway through the sorted batch, the entries already sent are trimmed off (`RemoveRange(0, count)`) and the exception is rethrown; the unsent remainder stays queued for the next `Relay` call.
- `Count` reports only the active non-deferrable list. Pending deferrable and already deferred entries are excluded.

### Higher-Order Events

"Higher-order" here means events *about* another event type. They are vocabulary only: no dispatcher, queue, channel, history, or system base automatically cancels, pauses, resumes, or reverts anything. Application/system listeners must implement those semantics.

#### `IHigherOrderEvent`
```csharp
public interface IHigherOrderEvent
{
    Type InnerEventType { get; }
}
```
Base contract for every control marker below. It does not extend `IEvent`, and neither do `ICancelEvent`, `IPauseEvent`, `IResumeEvent`, or `IRevertEvent`. The concrete cancel/pause/resume classes are sendable because they also inherit `SingletonEvent<...>`, which implements `IEvent`.

#### `ICancellableEvent` / `ICancelEvent`
`ICancellableEvent : IEvent` marks an ordinary event as cancellable vocabulary. `ICancelEvent : IHigherOrderEvent` marks a cancellation request, and `HOEvents.Cancel<TEvent>` is its concrete singleton. Sending it does not interrupt an in-progress `Damaged` dispatch; an application listener must store and enforce whatever cancellation policy is intended.

#### `IPausableEvent` / `IPauseEvent` / `IResumeEvent`
Same shape: `IPausableEvent : IEvent` opts an event in; `HOEvents.Pause<TEvent>` and `HOEvents.Resume<TEvent>` (`TEvent : IPausableEvent`, both singletons) are the control events sent to pause and later resume it.

#### `IRevertableEvent` / `IRevertEvent`
`IRevertableEvent : IEvent` opts an event in. `HOEvents.Revert<TEvent>` is a payload-carrying `readonly record struct`. **Known defect:** it implements only `IRevertEvent`, whose hierarchy does not extend `IEvent`, so `Dispatcher.Send`, `EventQueue.Send`, and `EventChannel.Send` reject it at compile time. Define an application revert event that implements both `IEvent` and `IRevertEvent`, or fix the interface hierarchy before using the built-in type.

#### `HOEvents`
Static container nesting all four concrete control events (`Cancel<TEvent>`, `Pause<TEvent>`, `Resume<TEvent>`, `Revert<TEvent>`) described above.

#### Implementing higher-order semantics

Keep the policy explicit. Given an application `Dispatcher<string, IEvent> dispatcher`, a `Damaged` event, and an `ApplyDamage` function, this fragment makes `Cancel<Damaged>` cancel the *next* damage event for one driver; it is application state, not dispatcher behavior:

```csharp
var cancelNextDamage = false;

dispatcher.Listen<HOEvents.Cancel<Damaged>>(
    (string _, in HOEvents.Cancel<Damaged> _) => {
        cancelNextDamage = true;
        return false;
    });

dispatcher.Listen<Damaged>((string target, in Damaged damage) => {
    if (cancelNextDamage) {
        cancelNextDamage = false;
        return false;
    }

    ApplyDamage(target, damage);
    return false;
});
```

For concurrency, store such policy per target behind synchronization or process both control and ordinary events through one consumer queue. To work around the built-in revert defect, define a payload that explicitly implements both required interfaces:

```csharp
public readonly record struct RevertDamaged(Damaged Value)
    : IEvent, IRevertEvent
{
    public Type InnerEventType => typeof(Damaged);
}
```

### Histories

A history is an append-only log of `(target, event)` pairs. Nothing in `Dispatcher`/`EventChannel`/`EventQueue` writes to one automatically — a caller (typically an `IEventListener`) must call `Record` explicitly, e.g. from inside a listener callback, to opt specific events into the log. The two implementations trade unbounded retention for a fixed memory footprint.

#### `IHistory<TTarget, TEvent>`
```csharp
public interface IHistory<TTarget, TEvent>
    : IReadOnlyList<EventPair<TTarget, TEvent>>, IDisposable
    where TTarget : notnull
    where TEvent : IEvent
{
    EventPair<TTarget, TEvent>? Last { get; }
    void Record(in TTarget target, in TEvent e);
}
```
Read-only-list-plus-append contract: indexable and enumerable via `IReadOnlyList<EventPair<TTarget, TEvent>>`, disposable, with `Last` for O(1) access to the most recent entry and `Record` as the sole write path.

#### `EventPair<TTarget, TEvent>`
```csharp
public readonly record struct EventPair<TTarget, TEvent>(TTarget Target, TEvent Event) where TEvent : IEvent;
```
The value stored per log entry; value-equality and hashing come for free from the `record struct`.

#### `InfiniteHistory<TTarget, TEvent>`
Backed by a `List<EventPair<TTarget, TEvent>>` — unbounded growth, amortized O(1) `Record`, and linear `IndexOf`/`Contains`. `Dispose` clears the list, but methods do not check `_disposed`; a later `Record` repopulates it. Stop using a history once disposed.

#### `SizedHistory<TTarget, TEvent>`
A fixed-capacity ring buffer backed by `MemoryOwner<EventPair<TTarget,TEvent>>`. `Record` overwrites once full and increments `_version`. **Known defects:** before the buffer is full, indexing/enumeration starts at `_lastIndex` and can expose unwritten entries; changing `Capacity` copies physical storage without rebuilding logical order or clamping `Count`/`_lastIndex`; non-positive values are not rejected by the setter; the finalizer path does not dispose `_events`; and public operations do not provide a consistent `ObjectDisposedException` guard. Use a fixed positive capacity, test partially filled behavior, dispose explicitly, and stop using the instance afterward.

Use `SizedHistory` when only the last N events matter (e.g. a debug overlay, a short undo buffer); use `InfiniteHistory` for a full, unbounded audit trail.

## Usage

```csharp
using System;
using System.Threading.Tasks;

using Sia;

file static class EventPatterns
{
    private readonly record struct Damaged(int Amount) : ICancellableEvent;

    private sealed class LoggingListener : IEventListener<string>
    {
        public bool OnEvent<TEvent>(string target, in TEvent e)
            where TEvent : IEvent
        {
            Console.WriteLine($"[{target}] {typeof(TEvent).Name}");
            return false;
        }
    }

    private sealed class RecordingListener<TTarget, TEvent>(
        IHistory<TTarget, TEvent> history) : IEventListener<TTarget>
        where TTarget : notnull
        where TEvent : IEvent
    {
        public bool OnEvent<UEvent>(TTarget target, in UEvent e)
            where UEvent : IEvent
        {
            if (e is TEvent typed) {
                history.Record(target, typed);
            }
            return false;
        }
    }

    public static async Task RunAsync()
    {
        var dispatcher = new Dispatcher<string, IEvent>();

        dispatcher.Listen<Damaged>((string target, in Damaged damage) => {
            Console.WriteLine($"{target} took {damage.Amount} damage");
            return damage.Amount >= 100; // true removes this listener.
        });
        dispatcher.Listen("boss-1", new LoggingListener());

        using var history = new InfiniteHistory<string, IEvent>();
        dispatcher.Listen(new RecordingListener<string, IEvent>(history));

        dispatcher.Send("boss-1", new Damaged(42));
        dispatcher.Send("boss-1", HOEvents.Cancel<Damaged>.Instance);

        IEventUnion bossEvents =
            EventUnion.Of<Damaged, HOEvents.Cancel<Damaged>>();
        Console.WriteLine(bossEvents.EventTypes.Types.Length);

        // EventChannel requires one externally synchronized context.
        var channel = new EventChannel<string, IEvent>();
        channel.Send("boss-1", new Damaged(10));
        channel.Relay(dispatcher);

        // EventQueue supports many producers and one draining consumer.
        var queue = dispatcher.CreateEventQueue();
        await Task.Run(() => queue.Send("boss-1", new Damaged(5)));
        queue.Submit();
    }
}
```

## Design Notes

- **Swap-remove during dispatch.** `Dispatcher.ExecuteListeners` lets a listener unregister *itself* mid-iteration by returning `true`. Removal is a swap-with-last: `listeners[i] = listeners[length - 1]; length--;`, then it re-checks index `i` (the newly swapped-in entry) in a `while` loop in case *that* one also asks to unlisten, until either it doesn't or `length` collapses to `i`. Only after the whole loop finishes does a `finally` block call one `listeners.RemoveRange(length, initialLength - length)` to actually shrink the backing `List<T>` — a single trim instead of per-removal `RemoveAt` calls. Consequence: once any listener unlistens itself during a `Send`, relative fire order among the remaining listeners for that call is no longer guaranteed (the swapped-in tail entry can jump ahead of listeners it used to follow).
- **`_sending` guard is incomplete.** It blocks `Unlisten*`/`Clear`, not `Listen*`. A nested `Send` resets the same flag to `false` while the outer send is still iterating. Configure subscriptions outside dispatch and avoid nested send-plus-mutation flows.
- **Per-target removal has a bookkeeping defect.** With one target listener, `Unlisten(target, listener)` clears/pools the list without checking listener identity and leaves the dictionary entry in place. The pooled list can then be shared by another key. Prefer `UnlistenAll(target)` outside dispatch for target teardown.
- **`Clear()` does not reliably clear per-type listeners.** It sets `ArrayBuffer<object>.Count` to zero, but the physical array and lists remain, and later physical-bound access can rediscover them. Use `UnlistenAll<TEvent>()` for known types or replace the dispatcher/world.
- **O(1) type-indexed listener storage.** Per-event-type listener lists are not a `Dictionary<Type, _>` — they live in an `ArrayBuffer<T>` (Buffers module) slot at `EventTypeIndexer<UEvent>.Index`, a process-wide int assigned once per closed generic type via `Interlocked.Increment`. Lookup is array indexing plus one `object` cast back to `List<Listener<UEvent>>`; no hashing, no reflection.
- **Buffered senders erase the event type without losing it.** `EventQueue` and `EventChannel` both park pending events behind a private non-generic `ISender` whose sole implementation `Sender<UEvent>` stores `(Target, Event)` as strongly typed fields. The buffer itself is homogeneous (`ConcurrentQueue<ISender>` / `List<EventEntry>`), but delivery calls `sender.Send(receiver)`, which invokes `receiver.Send(Target, Event)` with `UEvent` statically reified again — so per-type listeners registered via `Listen<UEvent>` fire on delivery exactly as they would for a direct send. The concrete event type round-trips through the buffer instead of collapsing to `IEvent`; the price is one `Sender<UEvent>` class allocation per buffered event.
- **`EventChannel.InterlockedXor` is a hand-rolled lock-free read-modify-write.** `_swapTag` is flipped by a `CompareExchange` retry loop (read, compute `current ^ value`, CAS, retry on interference) — the file's one lock-free primitive and the reference shape for adding any other atomic bit operation not covered by the `Interlocked` surface.
- **`EventChannel` double buffering is bookkeeping, not synchronization.** `Relay` calls are serialized, but producers mutate lists without a lock. Externally serialize all `Send` and `Relay` calls.
- **Deferral has no timeout.** `IDeferrableEvent<TTarget>.ShouldDefer` is polled once per `Relay` call, not push-notified. An event whose predicate never returns `false` stays in the `_deferredEvents` linked list indefinitely — there's no backoff, expiry, or warning.
- **Priority sort is ascending and normally insertion-stable within one successful batch.** After partial failure and later buffer reuse, retained and newly assigned indices can reorder retry/new entries; there is no global FIFO guarantee across exceptions.
- **Partial-progress error handling in `Relay`.** If forwarding one event throws, already-forwarded entries in that batch are dropped (`RemoveRange(0, count)`) before rethrowing; the not-yet-sent tail is left in place so a caller that retries `Relay` doesn't redeliver events that already went through.
- **Singletons vs. payload-carrying control events.** `Cancel<TEvent>`, `Pause<TEvent>`, `Resume<TEvent>` are all `SingletonEvent`s (one shared `Instance` per closed `TEvent`, zero allocation after first touch) because they carry no data beyond `InnerEventType`. `Revert<TEvent>` breaks that pattern deliberately — reverting needs the original event's `Value`, so it's a `readonly record struct` instead, and every occurrence is a distinct value.
- **`SizedHistory` is a hand-rolled ring buffer with incomplete boundary handling.** Full-capacity overwrite is the intended shape, but partial-fill ordering, resizing, and finalizer cleanup require fixes/tests before general use.

## See Also

- [`./Worlds.md`](./Worlds.md) — `WorldDispatcher` specializes `Dispatcher` for `Entity` targets across an entire `World`.
- [`./Systems.md`](./Systems.md) — `SystemBase` combines a `Matcher` with an `IEventUnion` trigger/filter built from this module.
- [`./Entities.md`](./Entities.md) — `Entity` is the typical `TTarget` these dispatchers/queues/channels are instantiated with.
- [`./Auxiliary.md`](./Auxiliary.md) — `TypeUnion<T1..T16>`, `IGenericTypeHandler`, and the `TypeIndexer<T>` static-generic-cache idiom mirrored by `EventTypeIndexer<T>`.
- [`./Buffers.md`](./Buffers.md) — `ArrayBuffer<T>`, the growable backing store `Dispatcher` uses for O(1) type-indexed listener lists.
- [`Sia.CodeGenerators`](../Sia.CodeGenerators/README.md) — `[SiaEvents]` generates `IEventUnion` implementations for user-declared nested event families; `[Sia]` generates property command events.
