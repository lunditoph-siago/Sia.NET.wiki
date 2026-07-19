# `[SiaEvents]` Event Unions

Source: `SiaEventsGenerator.cs`, `SiaEventsGenerator.Attributes.cs`.

`[SiaEvents]` turns supported nested event declarations into an `IEventUnion`. The result can be used as a system trigger/filter or passed anywhere Sia expects event-type traversal.

## Declaration

```csharp
[SiaEvents]
public partial class MovementEvents
{
    public readonly record struct Started : IEvent;
    public readonly record struct Stopped : IEvent;
}
```

The annotated target can be a partial class or struct. Supported nested events are public, concrete, non-generic types assignable to `IEvent`.

## Generated Contract

The partial type implements `IEventUnion` and adds:

- `StaticEventTypes`, one cached `ITypeUnion` containing the nested event types;
- instance `EventTypes`, forwarding to the static value;
- `HandleEventTypes<THandler>`, which invokes a generic type handler for each event.

Use the generated union as a system trigger:

```csharp
public sealed class MovementObserver()
    : SystemBase(
        Matchers.Of<Position>(),
        new MovementEvents())
{
    public override void Execute(World world, IEntityQuery query)
    {
        foreach (var entity in query) {
            Console.WriteLine(entity.Get<Position>());
        }
    }
}
```

The union describes event types only. It does not buffer event values or assign semantics beyond normal dispatcher/system behavior.

## Preconditions and Limits

- Declare at least one qualifying nested event. The zero-event path indexes an empty collection and fails during generation.
- Nested events must be non-generic at this commit; generic declarations can produce invalid generated type syntax.
- Keep names distinct and valid after qualification.
- Keep the annotated type at namespace scope or one containing level deep.
- Make containing declarations `partial` where generated output needs to reproduce them.

For one-off triggers, `EventUnion.Of<T1, ...>()` is usually simpler. Use `[SiaEvents]` when the event family is a named domain concept or is shared by several systems.
