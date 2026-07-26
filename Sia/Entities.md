# Entities

## Source Files

| Path | Scope |
|---|---|
| `Sia/Entities/Entity.cs` | Entity handle and structural mutation |
| `Sia/Entities/EntityId.cs`, `Sia/Entities/EntityMap.cs` | Public identity and maps |
| `Sia/Entities/EntityStatePool.cs`, `Sia/Entities/EntityReference.cs` | Pooled lifetime state |
| `Sia/Entities/EntityDescriptor.cs` | Archetype metadata and offsets |
| `Sia/Entities/Matchers.cs` | Matcher factories/composition |
| `Sia/Entities/Interfaces/*` | Host, matcher, and query contracts |
| `Sia/Entities/Hosts/*` | Dense managed/native hosts |
| `Sia/Entities/Extensions/*` | Entity, host, and query operations |
| `Sia/Entities/TypeIndexers/InternalComponentIndexer.cs` | Component offset-slot index |

## `Entity`

`Entity` is a generation-safe `readonly struct` handle. Identity consists of an
internal state reference and a captured generation/id token.

```csharp
var entity = world.Create(HList.From(new Position(), new Velocity()));
entity.Destroy();
Console.WriteLine(entity.IsValid); // false
```

Properties:

- copies represent the same logical lifetime;
- equality/hash remain stable across archetype migration;
- destruction invalidates every retained copy;
- reused internal state receives another generation and id;
- `default(Entity)` is invalid;
- storage/component access on a stale handle throws `ObjectDisposedException`.

| API | Contract |
|---|---|
| `Id` | Captured logical-lifetime id |
| `Host` | Current host, or `null` for an invalid handle despite its non-nullable signature |
| `Slot`, `Descriptor`, `Boxed` | Current storage metadata; invalid access throws |
| `IsValid` | Generation and live-host check |
| `Contains<T>()`, `Contains(Type)` | Component membership |
| `Get<T>()` | Mutable component reference |
| `GetOrNullRef<T>()` | Null ref when component is absent |
| `Add`, `AddMany`, `AddBundle` | Migrate to an extended archetype |
| `Set` | Replace or add a component |
| `Remove`, `RemoveMany`, `RemoveBundle` | Migrate to a reduced archetype; `RemoveBundle<TBundle>()` needs `IStaticBundle`, `RemoveBundle<TBundle>(in TBundle)` needs `IBundle` |
| `GetHList`, `AsSpan` | Low-level structural/raw access |
| `Destroy` | Release and invalidate |

Direct component writes do not dispatch:

```csharp
entity.Get<Health>().Value = 10;          // silent
new Health.View(entity, world).Value = 20; // sends Health.SetValue
```

`EntityReference` is internal runtime state and is not an application handle.

## Identity Maps

`EntityId` wraps `int`; zero is the default/sentinel. Worlds reserve ids in
blocks.

```csharp
public class EntityMap<TValue> : Dictionary<EntityId, TValue>;
public class EntityMap : EntityMap<Entity>;
```

Maps do not remove destroyed entities automatically. Remove entries from
lifecycle callbacks or validate `IsValid`.

## Descriptors

Each closed HList archetype has one static `EntityDescriptor<TEntity>` holder
containing:

- ordered `ComponentInfo` entries (`Components`);
- a frozen `Type -> byte offset` map (`Offsets`);
- offset slots indexed by `InternalComponentIndexer<T>.Index` (`OffsetSlots`).

The non-generic `EntityDescriptor` record wraps one `TEntity`'s static state
(obtained via `EntityDescriptor.Get<TEntity>()`) behind `Type`, `MemorySize`,
and instance methods `GetOffset<T>()`/`Contains<T>()`. `GetOffset<T>()` throws
`ComponentNotFoundException` when absent. Duplicate component types are
rejected at archetype construction. `ComponentOffset<T>` is valid only for its
source archetype.

`EntityIndexer<TEntity,TComponent>.Offset` caches an offset or `-1` for a closed
archetype/component pair.

## Hosts

| Type | Storage/role |
|---|---|
| `ArrayEntityHost<TEntity>` | Managed array |
| `UnmanagedArrayEntityHost<TEntity>` | Native storage |
| `BufferEntityHost<TEntity,TBuffer>` | Dense storage base |
| `WorldEntityHost<TEntity,TInnerHost>` | World events and sibling acquisition |

Host contracts:

| Interface | Additional contract |
|---|---|
| `IEntityHost` | Lifecycle, structural mutation, raw access, sibling resolution |
| `IEntityHost<TEntity>` | Typed create/move/ref access |
| `IReactiveEntityHost` | Entity-created/released events |

`IEntityHost.TryGetSequentialBytes(out Span<byte> bytes)` is a default method
(`false` unless overridden) exposing contiguous storage for the sequential
iteration fast path; otherwise iteration falls back to `GetByteRef` per slot.
Implemented by `BufferEntityHost<TEntity,TBuffer>` (`ArrayEntityHost`,
`UnmanagedArrayEntityHost`) and `WorldEntityHost`.

Release uses swap-remove and updates the moved entity's slot. Structural changes
move out of the old host before installing the destination host/slot. Entity
identity does not change.

Only use unmanaged hosts when the complete HList is reference-free; the generic
API does not enforce this.

## Exceptions

| Type | Condition |
|---|---|
| `EntityException` | Base for entity/component exceptions |
| `ComponentNotFoundException` | Required component offset is absent |
| `ComponentConflictException` | Adding a component type already present |

`Remove<T>(out success)` reports an absent component with `false`; it does not
throw.

## Matchers

```csharp
var matcher = Matchers.Of<Position, Velocity>()
    .And(Matchers.Exclude<Dead>());
```

Factories: `Any`, `None`, `Of<T1..T16>`, `Exclude<T1..T16>`, `From`,
`FromExclusive`, `And`, `Or`, `Not`, `With`, `Without`, and the
`ITypeUnion.ToMatcher()`/`ToExclusiveMatcher()` extensions.

Known constraints:

- `Not` over multi-type inclusive/exclusive leaves is not a full De Morgan
  transformation;
- `Matchers.Any.With(types)` returns `Any` and loses the added requirement.

Use explicit `And`/`Or` leaves for these cases.

## Queries

```csharp
public interface IEntityQuery : IDisposable
{
    int Count { get; } // default implementation sums Hosts[i].Count
    int Version { get; }
    IReadOnlyList<IEntityHost> Hosts { get; }
}
```

`IReactiveEntityQuery` adds host-added/removed callbacks. `World.Query` returns
the world for `Matchers.Any` and otherwise caches by matcher equality. Disposing
a cached query removes it from the cache and can invalidate another holder.

Use callback queries for one-shot traversal:

```csharp
world.Query(Matchers.Of<Health>(), entity =>
    Console.WriteLine(entity.Get<Health>().Value));
```

## Iteration

Host/query extensions include `ForEach`, `ForSlice`, `Handle`, `Record`,
`RecordSlices`, runner/barrier overloads, and `*OnParallel` variants.

```csharp
query.ForSlice(static (
    Entity entity,
    ref Position position,
    ref Velocity velocity) => {
    position.Value += velocity.Value;
});
```

`IEntityQuery.ForSlice` (arity 1–4) also accepts a struct handler (`ref
THandler handler where THandler : ISliceHandler<C1[,C2,C3,C4]>`) instead of
a delegate, avoiding delegate allocation on hot paths; see
[`ISliceHandler`](Components.md#islicehandler):

```csharp
private struct MovementHandler : ISliceHandler<Position, Velocity>
{
    public void Handle(ref Position position, ref Velocity velocity)
        => position.Value += velocity.Value;
}

var handler = new MovementHandler();
query.ForSlice<Position, Velocity, MovementHandler>(ref handler);
```

Constraints:

- do not create, destroy, add, or remove entities in the host being iterated;
- the entity-count version guard is Debug-only; when a host has sequential
  storage (see Hosts), a separate Release-active guard instead catches
  reallocation mid-iteration and throws `InvalidOperationException`;
- parallel callbacks require disjoint rows and synchronized shared state;
- defer world/dispatcher structural mutation to a serialized phase;
- `GetOrNullRef<T>` still rejects an invalid entity.

See [Worlds](Worlds.md), [Systems](Systems.md), and [Components](Components.md).
