# `Aggregator<TId>`

## Source Files

| Path | Scope |
|---|---|
| `Sia.Prelude/Reactors/Aggregator/Aggregator.cs` | Group lifecycle and index |
| `Sia.Prelude/Reactors/Aggregator/Aggregation.cs` | Aggregation component and events |

Maintains one aggregation entity per distinct `Sid<TId>.Value`.
`TId` must implement `IEquatable<TId>` and be non-nullable.

`Aggregation<TId>` exposes `Id`, `First`, `Group`, `Count`, `Aggregator`,
`IsReadOnly` (always `false`), `EntityAdded`, and `EntityRemoved`. The group is
a pooled `IReadOnlySet<Entity>` owned by the aggregator.

```csharp
public readonly record struct TeamId(int Value);

var teams = world.AcquireAddon<Aggregator<TeamId>>();
world.Create(HList.From(Sid.From(new TeamId(1))));
world.Create(HList.From(Sid.From(new TeamId(1))));

if (teams.TryGet(new TeamId(1), out var groupEntity)) {
    Console.WriteLine(groupEntity.Get<Aggregation<TeamId>>().Count);
}
```

## Lifecycle

- First member: create aggregation entity and send `EntityAdded`.
- Additional member: add to the group and send `EntityAdded`.
- Rekey: remove from `Previous`, then add to `Value`.
- Removal: send `EntityRemoved`, then either destroy the aggregation if it is
  now empty, or update `First` if the removed entity was the current `First`.
- Empty groups return their set to the pool.

Re-resolve aggregation entities with `TryGet`, or `this[id]`, which throws
`KeyNotFoundException` instead of returning `false`. Removal can invalidate a
retained group handle.

Derive from `AggregatorBase<TId>` to customize the aggregation entity and
implement `CreateAggregationEntity()`. The default `Aggregator<TId>` creates an
entity containing only `Aggregation<TId>`.

## Constraints

- Use one `Aggregator<TId>` per world and closed `TId`.
- Group creation holds a `CollectionsMarshal` dictionary reference across
  synchronous entity creation. Re-entrant creation callbacks may invalidate it.
- Avoid re-entrant first-member creation.
- Mutate ids through `world.Execute(... Sid<TId>.SetValue ...)`.
- Serialize group updates; do not modify `Group`.
- Addon removal detaches reactor/query/dispatcher listeners.
