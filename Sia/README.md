# Sia Core (`Sia`)

This directory mirrors the top-level source categories in the core `Sia` project at commit `2490804`. Each module page states the preconditions and limitations that affect correct use. Contributor conventions are defined in [`../CONTRIBUTING.md`](../CONTRIBUTING.md).

| Source category | Documentation | Main responsibility |
|---|---|---|
| `Auxiliary/` | [Auxiliary](Auxiliary.md) | HLists, generic handlers, type unions, context, and utility collections. |
| `Buffers/` | [Buffers](Buffers.md) | Managed and native growable storage. |
| `Components/` | [Components](Components.md) | Component offsets, delegates, bundles, and generator contracts. |
| `Entities/` | [Entities](Entities.md) | Pooled entity handles, hosts, descriptors, matchers, queries, and iteration. |
| `Events/` | [Events](Events.md) | Synchronous dispatch, buffering, higher-order vocabulary, and histories. |
| `Runners/` | [Runners](Runners.md) | Inline/parallel scheduling and completion barriers. |
| `Serialization/` | [Serialization](Serialization.md) | Reflection host headers and MemoryPack world snapshots. |
| `Systems/` | [Systems](Systems.md) | System chains/stages, reactive collection, event systems, and functional systems. |
| `Worlds/` | [Worlds](Worlds.md) | World ownership, hosts, addons, commands, cached queries, and sub-worlds. |

## Dependency Direction

```text
Auxiliary ───────────────┐
Buffers ─────────────────┤
Components ──────────────┼─> Entities ─┐
Events ──────────────────┤             ├─> Worlds ─> Systems
Runners ─────────────────┘             │              ↑
                                       └──────────────┘
Worlds + Entities + Auxiliary ───────────> Serialization
```

This is a conceptual reading order inside one assembly, not a namespace-level acyclic dependency graph (`RequireSystemAttribute`, for example, points from Components to Systems). The most cross-cutting rules are explicit world/context ownership, stable entity lifetime, no structural mutation during iteration, deterministic disposal, and external synchronization for mutable event/reactor state.

## Safe Starting Pattern

```csharp
using var world = new World();
var entity = world.Create(HList.From(new Position(), new Velocity()));

var query = world.Query(Matchers.Of<Position, Velocity>());
query.ForSlice(static (ref Position position, ref Velocity velocity) => {
    position.Value += velocity.Value;
});
```

`World.Query` returns a cached shared query; the example intentionally does not dispose it. Define `Position` and `Velocity` as application component structs. For observable property mutation, use a generated view with the explicit world or call `world.Execute(entity, command)`.

## See Also

- [`../README.md`](../README.md) — solution-wide architecture and project map.
- [`../Sia.CodeGenerators/README.md`](../Sia.CodeGenerators/README.md) — generated API reference.
- [`../Sia.Prelude/README.md`](../Sia.Prelude/README.md) — optional indexing addons.
