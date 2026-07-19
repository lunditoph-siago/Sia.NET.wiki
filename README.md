# Sia.NET Reference

This reference describes source commit `2490804` of Sia.NET, targeting `net10.0` and `net10.0-browser`. It documents current behavior, including preconditions and feature-specific limitations, rather than intended behavior that is not implemented.

This branch is a standalone reference tree. Start with the project index below, then open the module that owns the API you are implementing, reviewing, or investigating.

## Project Index

| Project | Reference | Purpose |
|---|---|---|
| `Sia` | [`Sia/README.md`](Sia/README.md) | Core ECS storage, entities, events, worlds, systems, runners, and serialization. |
| `Sia.CodeGenerators` | [`Sia.CodeGenerators/README.md`](Sia.CodeGenerators/README.md) | Generated commands, views, bundles, event unions, and template components. |
| `Sia.Prelude` | [`Sia.Prelude/README.md`](Sia.Prelude/README.md) | Optional addon-based mapper, aggregator, and hierarchy indexes. |
| Contributor conventions | [`CONTRIBUTING.md`](CONTRIBUTING.md) | C# formatting, ownership, mutation, functional patterns, concurrency, and tests. |

## Core Module Index

| Source folder | Reference | Responsibility |
|---|---|---|
| `Sia/Auxiliary` | [Auxiliary](Sia/Auxiliary.md) | `HList`, generic handlers, type unions, type indexers, context, and utility collections. |
| `Sia/Buffers` | [Buffers](Sia/Buffers.md) | Managed and native growable buffers. |
| `Sia/Components` | [Components](Sia/Components.md) | Component offsets, callback families, bundles, and generator-facing contracts. |
| `Sia/Entities` | [Entities](Sia/Entities.md) | Entity handles, hosts, descriptors, matchers, queries, and iteration. |
| `Sia/Events` | [Events](Sia/Events.md) | Synchronous dispatch, buffering, histories, and higher-order event vocabulary. |
| `Sia/Runners` | [Runners](Sia/Runners.md) | Sequential and parallel scheduling plus completion barriers. |
| `Sia/Serialization` | [Serialization](Sia/Serialization.md) | Reflection-based host headers and MemoryPack component data. |
| `Sia/Systems` | [Systems](Sia/Systems.md) | System chains, stages, reactive collection, functional systems, and extraction. |
| `Sia/Worlds` | [Worlds](Sia/Worlds.md) | World ownership, hosts, addons, commands, cached queries, and sub-worlds. |

## Core Model

An entity's component set is represented by a closed `IHList` type and stored in an archetype host. An `Entity` points to its current host and slot; component access is by reference.

```csharp
var entity = world.Create(HList.From(
    new Position(0, 0),
    new Velocity(2, 1)));

ref var position = ref entity.Get<Position>();
```

Direct reference writes are silent. A `[Sia]`-generated view writes the property and sends its generated setter command as an event:

```csharp
public partial record struct Health([Sia] float Value);

new Health.View(entity, world).Value = 90;
```

Matchers select component sets. Systems attach behavior and optional event triggers to those selections. `SystemChain.CreateStage(world)` creates the runtime stage, and `Tick()` executes it in chain order.

## How to Read the Reference

Each page includes:

- the source files covered by the page;
- public contracts and important internal relationships;
- canonical usage;
- ownership, concurrency, and disposal rules;
- limitations that affect correct use at this commit.

Arity-generated families are described once with their actual maximum. Generated output is documented separately from hand-written source style.
