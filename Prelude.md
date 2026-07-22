# Sia.Prelude

`Sia.Prelude` contains optional world addons called reactors. They listen to events and maintain indexes so reads do not scan every entity.

| Reactor | Purpose |
|---|---|
| `Mapper<TId>` | One key to one entity; the last writer wins. |
| `Aggregator<TId>` | One key to a group of entities. |
| `Hierarchy<TTag>` | Parent/child relations and effective enabled state. |
| `Sia.Reactive` | Reducer-driven ECS composition; see [[Reactive]]. |

`Mapper` and `Aggregator` observe `Sid<TId>`. Change its value through the generated command:

```csharp
var mapper = world.AcquireAddon<Mapper<Guid>>();
var entity = world.Create(HList.From(Sid.From(Guid.NewGuid())));

world.Execute(entity, new Sid<Guid>.SetValue(Guid.NewGuid()));
```

A direct component write is silent and leaves the index stale.

## Safe use

- Acquire each reactor once per world and closed generic type.
- Removing a reactor detaches its listeners and disposes its owned query.
- Reactors run synchronously and are not thread-safe.
- Use only one `Aggregator<TId>` for each closed id type.
- Validate hierarchy parents, liveness, and cycles in application code.
- Destroy hierarchy children from a copied list, leaves first.

Use an application-owned dictionary or tree if these lifecycle constraints are unsuitable.
