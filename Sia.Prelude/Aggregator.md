# `Aggregator<TId>`

Source: `Reactors/Aggregator/Aggregator.cs`, `Reactors/Aggregator/Aggregation.cs`.

`Aggregator<TId>` maintains one materialized aggregation entity for every distinct `Sid<TId>.Value`. Each aggregation entity carries `Aggregation<TId>`, which points to the current group.

## `Aggregation<TId>`

The component exposes:

- `Id`, the group key;
- `First`, one current member;
- `Group`, a read-only view of the member set;
- `Count`;
- `Aggregator`, the owning aggregator;
- `EntityAdded` and `EntityRemoved` event payloads sent to the aggregation entity.

The underlying `HashSet<Entity>` is pooled by the aggregator and is returned when the group disappears.

## Setup

```csharp
public readonly record struct TeamId(int Value);
```

```csharp
using var world = new World();
var teams = world.AcquireAddon<Aggregator<TeamId>>();

var first = world.Create(HList.From(Sid.From(new TeamId(1))));
var second = world.Create(HList.From(Sid.From(new TeamId(1))));

if (teams.TryGet(new TeamId(1), out var teamEntity)) {
    ref readonly var team = ref teamEntity.Get<Aggregation<TeamId>>();
    Console.WriteLine(team.Count); // 2
}
```

The indexer returns the `Aggregation<TId>` value for a known key. Prefer `TryGet` when absence is expected.

## Membership Lifecycle

When the first member for a key appears, `Aggregator<TId>` creates an aggregation entity with an `Aggregation<TId>` component, initializes its group, assigns `First`, and sends `EntityAdded`.

Additional members join the same set. Rekeying through `Sid<TId>.SetValue` removes the entity from its previous group and adds it to the new group.

When a member leaves:

1. remove it from the set;
2. send `EntityRemoved`;
3. update `First` if necessary;
4. if the set is empty, remove the key, return the set to the pool, and destroy the aggregation entity.

Aggregation entity handles can therefore become stale after any removal. Re-resolve with `TryGet` instead of caching them.

Aggregation-entity release repairs key collisions with the same remove-then-restore idiom as `Mapper.RemoveMap`: `OnAggregationReleased` unconditionally removes the key, then re-adds the removed value if it was not the entity being released — one dictionary operation in the common case, self-healing when a stale handle is released after another entity took over the key.

## Creation Re-entrancy Limitation

`AddToAggregation` holds a dictionary value reference from `CollectionsMarshal.GetValueRefOrAddDefault` while `CreateAggregationEntity()` synchronously creates an entity. Creation callbacks can mutate the same dictionary and invalidate that reference.

The aggregation-host callbacks are also shared per closed `TId`, so multiple aggregators for the same id type can observe/cross-wire creation state.

At commit `2490804`:

- use at most one `Aggregator<TId>` per world/closed id type;
- avoid re-entrant group creation callbacks;
- stress-test first-key creation and dictionary growth for production workloads.

## Ownership and Concurrency

- Treat the aggregator as a world-lifetime addon.
- Mutate ids through `world.Execute(... SetValue ...)`.
- Serialize all group updates on the world thread.
- Do not modify `Group`; it is exposed as read-only and owned by the aggregator.
- Do not structurally move member entities while they are stored in the group set.
