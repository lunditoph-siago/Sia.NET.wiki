# Sia.NET

Sia is an Entity Component System (ECS) for .NET. Components hold data, entities group components, and systems process matching entities.

> This wiki describes source commit `2490804`, targeting .NET 10. Keep the runtime and source-generator versions aligned.

## Core terms

| Term | Plain-language meaning |
|---|---|
| `World` | Owns component storage, entities, events, addons, and queries. |
| `Entity` | A pooled handle to one item in a world. |
| Component | A small value such as position, velocity, or health. |
| Query | Selects entities containing required components. |
| System | Runs behavior over a query. |

## Minimal example

Reference the `Sia` project, then run:

```csharp
using System;

using Sia;

file static class Program
{
    private record struct Position(float X, float Y);
    private record struct Velocity(float X, float Y);

    public static void Main()
    {
        using var world = new World();

        var entity = world.Create(HList.From(
            new Position(0, 0),
            new Velocity(2, 1)));

        world.Query(Matchers.Of<Position, Velocity>())
            .ForSlice(static (ref Position position, ref Velocity velocity) => {
                position.X += velocity.X;
                position.Y += velocity.Y;
            });

        Console.WriteLine(entity.Get<Position>());
        entity.Destroy();
    }
}
```

The world stores the entity in an archetype containing `Position` and `Velocity`. The query selects that archetype and updates both components by reference.

For reusable behavior, put the callback in a `SystemBase` class or add it to a `SystemChain`, create one stage, and call `stage.Tick()` each frame.

## Essential rules

- Create the complete initial component set with `HList.From(...)` when possible.
- Check `Contains<T>()` before optional `Get<T>()` access.
- Do not retain an entity after `Destroy()` or cache its slot.
- Do not add, remove, or destroy entities while iterating their host.
- Pass `world` explicitly to generated views and commands.
- Dispose stages and worlds deterministically.

Read [[Code Generators]] for observable component properties, [[Prelude]] for optional indexes and hierarchies, and [[Architecture]] for the compact internal model.
