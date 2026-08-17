# `[SiaEvents]`

## Source Files

| Path | Scope |
|---|---|
| `Sia.CodeGenerators/SiaEventsGenerator.cs` | Event-union analysis and emission |
| `Sia.CodeGenerators/SiaEventsGenerator.Attributes.cs` | `[SiaEvents]` declaration |

Generates a named `IEventUnion<TSelf>` from qualifying nested event types.

```csharp
namespace Example;

[SiaEvents]
public partial class MovementEvents
{
    public readonly record struct Started : IEvent;
    public readonly record struct Stopped : IEvent;
}
```

Generated members:

- `StaticEventTypes`;
- instance `EventTypes`;
- static `HandleEventTypes(IGenericTypeHandler<IEvent>)`.

The non-generic `IEventUnion.Handle` forwarding to `HandleEventTypes` is a
default interface method on `IEventUnion<TSelf>` itself, not generated output.

```csharp
public sealed class MovementObserver()
    : SystemBase(Matchers.Of<Position>(), new MovementEvents())
{
    public override void Execute(WorldContext context, IEntityQuery query)
    {
        foreach (var entity in query) {
            Console.WriteLine(entity.Get<Position>());
        }
    }
}
```

## Constraints

- Target: partial class or struct.
- Requires at least one public, concrete, non-generic nested `IEvent`.
- Containing declarations reproduced by generated output must be `partial`.
- Keep the target at namespace scope or one containing level deep.
- The union contains event types only; it does not store event values.

Use `EventUnion.Of<T1, ...>()` for unnamed one-off unions.

See [Events](../Sia/Events.md).
