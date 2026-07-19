# `Mapper<TId>`

Source: `Reactors/Mapper/Mapper.cs`.

`Mapper<TId>` maintains a live one-to-one lookup from `Sid<TId>.Value` to an entity. It derives from `ReactorBase<TypeUnion<Sid<TId>>>` and implements `IReadOnlyDictionary<TId, Entity>`.

## Public Surface

The mapper exposes normal read-only dictionary members:

- `Count`, `Keys`, and `Values`;
- `this[TId key]`;
- `ContainsKey`;
- `TryGetValue`;
- generic and non-generic enumeration.

## Setup and Lookup

```csharp
using Sia;
using Sia.Reactors;

using var world = new World();
var mapper = world.AcquireAddon<Mapper<Guid>>();

var playerId = Guid.NewGuid();
var player = world.Create(HList.From(Sid.From(playerId)));

if (mapper.TryGetValue(playerId, out var resolved)) {
    Console.WriteLine(ReferenceEquals(player, resolved));
}
```

The reactor replays existing matching entities during initialization and observes later creates/releases through host callbacks.

## Rekeying

```csharp
var newId = Guid.NewGuid();
world.Execute(player, new Sid<Guid>.SetValue(newId));
```

The command updates `Sid.Previous` and `Sid.Value`. The mapper's listener removes the previous key and installs the new key.

Do not mutate `Sid<TId>` by reference; no command event means no index update.

## Collision Semantics

`AddMap` assigns `_maps[id] = entity`. When several entities use the same key, the most recently added/rekeyed entity wins.

Removal is defensive: if a stale entity is removed after another entity became the current value, the mapper restores the current mapped entity rather than deleting it.

The mapper does not enforce key uniqueness or report collisions. Validate at the application boundary when duplicates are invalid.

## Lifetime Rules

- Treat the mapper as a world-lifetime addon because generic reactor cleanup is defective at this commit.
- Do not dispatch mapper-related commands concurrently.
- Do not retain a resolved entity beyond its logical lifetime.
- Avoid archetype moves while an entity participates in entity-keyed reactor structures.

Use `Mapper<TId>` for a convenient live index. Use an application-owned dictionary if collisions must throw, the index needs a shorter lifetime, or updates need transaction boundaries.
