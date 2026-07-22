# Events

## Source Files

| Path | Scope |
|---|---|
| `Sia/Events/Dispatcher.cs` | Synchronous dispatch |
| `Sia/Events/EventUnion.cs` | Generic event unions |
| `Sia/Events/EventQueue.cs` | Concurrent ingress queue |
| `Sia/Events/EventChannel.cs` | Priority/deferred relay |
| `Sia/Events/Interfaces/*` | Event contracts |
| `Sia/Events/HigherOrder/*` | Higher-order event vocabulary |
| `Sia/Events/Histories/*` | Infinite and sized histories |
| `Sia/Events/SingletonEvent.cs` | Shared marker-event base |
| `Sia/Events/EventTypeIndexer.cs` | Per-event-type integer index |
| `Sia/Events/Extensions/EventQueueExtensions.cs` | `CreateEventQueue` factory |

Dispatch is synchronous unless an event queue/channel is used.

## Contracts

```csharp
public interface IEvent;

public interface IEventSender<in TTarget, in TEvent>
    where TEvent : IEvent
{
    void Send<UEvent>(TTarget target, in UEvent e)
        where UEvent : TEvent;
}
```

Typed listeners return `true` to unsubscribe after delivery.

Entity-targeted specializations are available as `Dispatcher<TEvent>`,
`Dispatcher`, `EventQueue<TEvent>`, `EventQueue`, `EventChannel<TEvent>`, and
`EventChannel`. `WorldDispatcher` derives from `Dispatcher<IEvent>`.

## Dispatcher

Listener groups run in this order:

1. global listeners;
2. event-type listeners;
3. target listeners.

`WorldDispatcher` keys target listeners by `EntityId`.

```csharp
world.Dispatcher.Listen<Damage>(
    static (entity, in Damage damage) => false);
world.Send(entity, new Damage(5));
```

Rules:

- nested `Send` is supported through a send-depth guard;
- `Unlisten`, `UnlistenAll`, and `Clear` throw during any active send;
- listeners added during a send are excluded from the current snapshotted group;
- dispatcher operations are not thread-safe;
- `Clear()` can leave typed lists reachable through physical buffer slots; use
  `UnlistenAll<TEvent>()` when exact typed cleanup is required.

## Event Unions

`EventUnion<T1..T16>` and `[SiaEvents]` implementations expose
`IEventUnion<TSelf>`:

```csharp
public interface IEventUnion<TSelf> : IEventUnion
    where TSelf : IEventUnion<TSelf>
{
    static abstract void HandleEventTypes(
        IGenericTypeHandler<IEvent> handler);
}
```

Unions contain types only. Use them as system triggers/filters.

`SingletonEvent<TEvent>.Instance` provides one shared instance for stateless
marker events, including `WorldEvents` lifecycle markers.

## Deferred Delivery

### `EventQueue<TTarget,TEvent>`

- multi-producer `ConcurrentQueue` ingress;
- one serialized `Submit()` consumer;
- receiver runs synchronously on the submit thread.

```csharp
var queue = new EventQueue<Entity, IEvent>(world.Dispatcher);
queue.Send(entity, new Damage(1));
queue.Submit();
```

`receiver.CreateEventQueue<TTarget,TEvent>()` is the equivalent extension
factory.

### `EventChannel<TTarget,TEvent>`

- double-buffered priority relay;
- `ISortableEvent.Priority` ordering;
- `IDeferrableEvent<TTarget>` retention;
- locked `Relay`, but unsynchronized producer-side `Send`;
- failed relay leaves unsent entries for a later relay.

Use `EventQueue` for concurrent producers.

## Histories

`EventPair<TTarget,TEvent>` is a `(TTarget Target, TEvent Event)` record struct.

```csharp
public interface IHistory<TTarget,TEvent>
    : IReadOnlyList<EventPair<TTarget,TEvent>>, IDisposable
    where TTarget : notnull
    where TEvent : IEvent
{
    EventPair<TTarget,TEvent>? Last { get; }
    void Record(in TTarget target, in TEvent e);
}
```

- `InfiniteHistory`: unbounded list;
- `SizedHistory`: `MemoryOwner` ring buffer with mutable `Capacity`.

For `SizedHistory`, use a fixed positive capacity, test partial-fill order, and
dispose explicitly. Capacity changes and finalizer cleanup are not reliable.

## Higher-Order Events

| Event-side interface | Control event/interface |
|---|---|
| `ICancellableEvent` | `HOEvents.Cancel<T>` / `ICancelEvent` |
| `IPausableEvent` | `HOEvents.Pause<T>`, `Resume<T>` / `IPauseEvent`, `IResumeEvent` |
| `IRevertableEvent` | `HOEvents.Revert<T>` / `IRevertEvent` |

Control interfaces derive from `IHigherOrderEvent`, which exposes
`InnerEventType`. They define vocabulary only; application code implements
policy. `HOEvents.Revert<TEvent>` does not implement `IEvent` through its current
interface hierarchy and is not directly sendable.

## Commands

`ICommand : IEvent`. `World.Execute` mutates first and sends the command once.
Direct component-reference writes do not send commands.

See [Worlds](Worlds.md), [Systems](Systems.md), and
[Generated Event Unions](../Sia.CodeGenerators/Event-Unions.md).
