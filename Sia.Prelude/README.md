# Sia.Prelude Reference

`Sia.Prelude` is an optional `net10.0` / `net10.0-browser` library built on the public Sia addon, query, command, and dispatcher APIs.

Its reactors maintain derived indexes from world events. They trade memory and lifecycle complexity for fast application reads.

```xml
<ProjectReference Include="..\Sia.Prelude\Sia.Prelude.csproj" />
```

## Feature Index

| Feature | Detailed reference | Use case |
|---|---|---|
| `ReactorBase`, `Sid<TId>` | [Common Reactor Infrastructure](Common.md) | Authoring reactors and assigning observable keys. |
| `Mapper<TId>` | [Mapper](Mapper.md) | One key resolves to one current entity. |
| `Aggregator<TId>` | [Aggregator](Aggregator.md) | One key resolves to a materialized group of entities. |
| `Hierarchy<TTag>` | [Hierarchy](Hierarchy.md) | Parent/child indexing and inherited enabled state. |

## Source Layout

| Source path | Responsibility |
|---|---|
| `Reactors/Common/ReactorBase.cs` | Addon lifecycle, dispatcher-listener registration, and entity-host observation. |
| `Reactors/Common/Components/Sid.cs` | Shared observable identifier component. |
| `Reactors/Mapper/Mapper.cs` | Last-writer-wins key-to-entity dictionary. |
| `Reactors/Aggregator/Aggregation.cs` | Group component and group membership events. |
| `Reactors/Aggregator/Aggregator.cs` | Key-to-group maintenance and aggregation-entity ownership. |
| `Reactors/Hierarchy/Node.cs` | Parent, children, local enabled, and effective enabled state. |
| `Reactors/Hierarchy/Hierarchy.cs` | Root/child indexes and enabled-state propagation. |

## Shared Operational Model

Reactors are `IAddon` implementations acquired from a world:

```csharp
var mapper = world.AcquireAddon<Mapper<Guid>>();
```

They subscribe to the world's synchronous dispatcher and to reactive-host create/release callbacks. Internal dictionaries and sets are not synchronized. All observed mutation should occur on one serialized world thread unless the application adds its own coordination.

At commit `2490804`, generic reactor cleanup calls `base.OnInitialize` instead of `base.OnUninitialize`. Listener cleanup therefore does not complete. Treat every Prelude reactor as a world-lifetime addon: acquire it once, do not remove/re-add it, and dispose the owning world deterministically.

## Choosing a Reactor

- Use `Mapper<TId>` for unique names, external ids, or one current owner per key.
- Use `Aggregator<TId>` for teams, categories, partitions, or other one-to-many groups.
- Use `Hierarchy<TTag>` for scene, UI, ownership, or transform trees when the application can validate the graph.

If an index has a shorter lifetime than the world, needs cross-thread writes, or requires transactional consistency, prefer an application-owned collection with explicit lifecycle rules.
